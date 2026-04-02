# OS Lab3 实验报告

严洪钧 20302010015

---



## 运行效果展示

#### 通过测试截图:

![image-20221012174308763](/Users/jasonyan/Library/Application Support/typora-user-images/image-20221012174308763.png)

#### 将时钟中断间隔改为`1ms`，并将`arch_wfi()`注释后，附带调试信息的截图:

![image-20221012175102807](/Users/jasonyan/Library/Application Support/typora-user-images/image-20221012175102807.png)

  ... ...

![image-20221012175143892](/Users/jasonyan/Library/Application Support/typora-user-images/image-20221012175143892.png)

调试信息包含：

- `sched`时的状态变化、`pick_next`时CPU选择的线程
- `pid`被分配与回收的信息

从中可以看出线程被正确调度、pid被回收后可重复利用（上图为例，pid为5和8的线程被`recycle`后再次被`assign`）



## 实现思路和创新点

#### 并发问题的解决

本次lab中主要通过进程树锁`plock`与调度器锁`rqlock`解决并发问题，整体思路如下：

- 对于进程树相关操作，每次操作或访问节点信息时都先取`plock`再释放

- 对于调度器相关操作，通过模块的抽象与隔离，外部只会调用`sched`与`activate_proc`两个接口，因此只需确保这两个函数持有锁，`sched.c`中的其他函数不必再取`rqlock`

- 特别的，当子进程`exit`，父进程`wait`时，需要保证如下执行顺序：

  1. 子进程`post_sem`父进程，通知自己退出
  2. 子进程`sched(ZOMBIE)`进行上下文切换
  3. 父进程在`wait`中清理子进程的资源

  其中必须保证2结束后，再执行3，否则资源被释放后，上下文切换会出错

  针对此，解决方案如下：

  1. 子进程`exit`时，先取`plock`，`post_sem`后，取`rqlock`，再释放`plock`，最后调用`sched(ZOMBIE)`

     ```C
     NO_RETURN void exit(int code)
     {
         setup_checker(exit_checker);
         _acquire_spinlock(&plock);
         post_sem(&this->parent->childexit);
         // ** 这两行使得两个锁无缝衔接
         lock_for_sched(exit_checker);
         _release_spinlock(&plock);
         // **
         sched(exit_checker, ZOMBIE);
     }
     ```

  2. 父进程再接收到`childexit`信号量后，先取`plock`，在`children`中找到退出的子进程；在释放子进程资源前，必须先取得`rqlock`（根据1的逻辑，能够取得`rqlock`代表子进程`sched(ZOMBIE)`执行完毕）

     ```C
     int wait(int* exitcode)
     {
         if (wait_sem(&this->childexit))
         {
             _acquire_spinlock(&plock); // 先取到plock
             _for_in_list_skip_head(child, &this->children)
             {
                 auto p = container_of(child, struct proc, ptnode);
                 if (is_zombie(p)) // 这里取到了rqlock
                 {
                     *exitcode = p->exitcode;
                     ret_pid = p->pid;
                     _detach_from_list(&p->ptnode);
                     // 取到rqlock后才能释放资源
                     recycle_pid(ret_pid);
                     kfree_page(p->kstack);
                     kfree(p);
                     break;
                 }
             }
             _release_spinlock(&plock);
         }
         return ret_pid;
     }
     ```



#### 调度器

- 使用队列作为基础的数据结构
- 当进程被更新成`RUNNABLE`时，将其加入队尾
- `pick_next`时，每次从队首取出`RUNNABLE`的进程



#### pid的分配与回收

- 设置一个链表`available_pids`用于持有被回收的pid
- 记录目前分配过的最大的pid
- 分配：
  - 检查`available_pids`中是否有元素
  - 若有，取出其中一个元素，将元素记录的pid返回，调用`kfree`释放空间
  - 若没有，返回`++最大的pid`
- 回收：
  - 当子进程在父进程的`wait`中被清理时，调用回收函数，已子进程的pid作为参数
  - 在回收函数中，根据传入的pid，调用`kalloc`包装成一个记录有该pid的链表节点



## 思考题

Q：一般情况下，只能选择root_proc和当前进程为新进程的父进程，为什么?

A：在刚开始时，新进程的父进程是root_proc，之后所有新进程均是在当前进程执行过程中创建的，因此启动时将当前进程（也可能就是root_proc）设置为新进程的父进程。



Q：真正的入口函数是 ，然后才进入指定的入口函数，为什么要这样设计？

A：在调度器使用`sched`调度进程时，要首先取得进程树锁，而调度过程中会进行上下文切换，因此需要在新进程中释放调度器锁（这里调度器锁的获取与释放是进程之间交错配对的），所以，需要设置统一的入口，在执行期望的子进程之前，先在入口处将调度器锁释放。（有点像面向切面编程的思想？）



Q：直接调用`sched(SLEEPING)`会怎么样?

A：进程有可能再也不会被唤醒，因而也不会结束，变成了不可回收的资源。



Q：如何分辨进程是因为`signal`唤醒还是正常唤醒?

A：正常唤醒时，以提供的代码为例，会将WaitData的up标记为true，从而可以通过该标记判断。



Q：直接return会怎么样?

A：不会通知父进程自己已经结束，且不会将自己状态更改为`ZOMBIE`。这可能导致，父进程一直在wait子进程，不再被唤醒；子进程资源也无法得到释放。

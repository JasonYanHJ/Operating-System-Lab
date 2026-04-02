# OS Lab4 实验报告

严洪钧 20302010015

---



## 运行效果展示

#### 通过测试截图

![image-20221019144420202](/Users/jasonyan/Library/Application Support/typora-user-images/image-20221019144420202.png)

![image-20221019144417044](/Users/jasonyan/Library/Application Support/typora-user-images/image-20221019144417044.png)

![image-20221019144412088](/Users/jasonyan/Library/Application Support/typora-user-images/image-20221019144412088.png)

![image-20221019144401928](/Users/jasonyan/Library/Application Support/typora-user-images/image-20221019144401928.png)

- 测试结束后，只有三个CPU继续间隔5s打印"living"，因为还有一个CPU在不断执行关中断的root_proc



## 实现思路和创新点

#### `pt.c`中的`get_pte()`与`free_pgdir()`

- 由于4级页表的查询方式逻辑相同，定义宏用于获得下一级的地址（当`alloc`为false时直接return NULL）

  ```C
  // get next pte if exist,
  // otherwise, return NULL or alloc according to the 'alloc' flag
  #define getNextAddr(pte, alloc) ({        \
      if (!pte)                             \
      {                                     \
          if (!alloc)                       \
              return NULL;                  \
          auto pt = kalloc_page();          \
          memset(pt, 0, PAGE_SIZE);         \
          pte = K2P(pt) | PTE_TABLE;        \
      }                                     \
      (PTEntriesPtr) P2K(PTE_ADDRESS(pte)); \
  })
  
  PTEntriesPtr get_pte(struct pgdir *pgdir, u64 va, bool alloc)
  {
      if (!pgdir->pt)
      {
          if (!alloc)
              return NULL;
          pgdir->pt = kalloc_page();
          memset(pgdir->pt, 0, PAGE_SIZE);
      }
      PTEntriesPtr pt1, pt2, pt3;
      pt1 = getNextAddr(pgdir->pt[VA_PART0(va)], alloc);
      pt2 = getNextAddr(pt1[VA_PART1(va)], alloc);
      pt3 = getNextAddr(pt2[VA_PART2(va)], alloc);
  
      return &pt3[VA_PART3(va)];
  }
  ```

- 通过递归方式完成页表的释放，返回条件为传入指针为空或达到第四级

  ```C
  void free_pt(PTEntriesPtr pt, int level)
  {
      if (!pt || !PTE_ADDRESS((u64)pt) || level == 4)
          return;
      for (int i = 0; i < 512; i++)
          free_pt((PTEntriesPtr)P2K(PTE_ADDRESS(pt[i])), level + 1);
      kfree_page(pt);
  }
  
  void free_pgdir(struct pgdir *pgdir)
  {
      free_pt(pgdir->pt, 0);
  }
  ```



#### 系统调用与`kill()`方法

代码较为简单，根据文档要求编写了相应代码，其中用户态内存空间的切换由`sched()`自行调用`attach_pgdir()`主动完成。



#### 调度器的改进

- 调度器维护一个FIFO的RUNNABLE进程队列，新进程或被动调度出去的进程会被加入到队尾

- 当进程从`SLEEPING`被唤醒后，直接加入队首，作为等待后的补偿（运行lab3测试程序，发现进程的完成顺序得到了改善）

- 调度器会在每次调用`sched()`时设置一个`10ms`的计时器，计时器触发时将调用`sched(RUNNABLE)`将当前进程调度出去

- 进程主动调用`sched()`后也将重设计时器（被kill的进程转变为非ZOMBIE状态时不重设）

- 简单封装了`reset_cpu_timer()`方法，使得计时器能像原本`reset_clock()`一样直接重设中断

  ```C
  // make sure to init 'timer.triggered' to 'true'
  // if the function is called to set the timer **for the first time** as well
  void reset_cpu_timer(struct timer* timer)
  {
      if (!timer->triggered)
          cancel_cpu_timer(timer);
      set_cpu_timer(timer);
  }
  ```

  从而在`sched()`内

  ```C
  static void simple_sched(enum procstate new_state)
  {
      auto this = thisproc();
      ASSERT(this->state == RUNNING);
      if (this->killed && new_state != ZOMBIE)
          return;
      reset_cpu_timer(&sched_timer[cpuid()]);
      // ...
  }
  ```

- 在`sched()`中重设计时器，使得调度器能够根据`next`进程的相关信息调整下一次中断前的间隔。比如，可以设置进程的优先级/运行总时间等，优先级高的进程能运行更长的时间。考虑到测试中并没有类似的需求以及时间原因，这只是一个将来可行的改进方法，目前还未实现。




## 思考题

Q：你可以想想为什么updates里让大家改一下activate呢?

A：当某个进程被kill时，该进程可能正在其他CPU中执行并以及通过`sched(ZOMBIE)`正常退出，此时不再需要通过`activate_proc()`唤醒进程来执行退出过程，所以不需要做任何处理；同时这种情况的发生是合理的，因此也不需要`PANIC()`



Q：修改你的`sched`代码，使其能够保证，如果当前进程带有killed标记，且new state不为zombie，则调度器直接返回，不做任何操作。(为什么?)

A：进程被kill后，应尽快执行退出过程（正常`sched(ZOMBIE)`退出或陷入中断后`exit(-1)`），因此，`new_state`不是`ZOMBIE`的调度没必要执行。

# OS Lab7 实验报告

严洪钧 20302010015

---



## 运行效果展示

#### 通过测试截图

![image-20221122025326068](/Users/jasonyan/Library/Application Support/typora-user-images/image-20221122025326068.png)

![image-20221122025350853](/Users/jasonyan/Library/Application Support/typora-user-images/image-20221122025350853.png)

![image-20221122025406305](/Users/jasonyan/Library/Application Support/typora-user-images/image-20221122025406305.png)

![image-20221122025422546](/Users/jasonyan/Library/Application Support/typora-user-images/image-20221122025422546.png)

![image-20221122025451842](/Users/jasonyan/Library/Application Support/typora-user-images/image-20221122025451842.png)



## 实现思路和创新点



#### container内的local pid分配与回收

``` C
struct container
{
    // ...
    // TODO: namespace (local pid?)
    int local_pid_upper_bound;
    ListNode available_local_pids;
    SpinLock local_pids_lock;
};
int assign_local_pid(struct container* group);
void recycle_local_pid(struct container* group, int pid);

```

- 分配回收机制与全局pid相同：
  - 用一个整形记录目前分配过的最大pid
  - 回收pid时将其加入available列表
  - 分配时从available列表中取出pid，若没有元素可取出，分配更大的pid
- container内分配与回收pid使用自己内部的小锁



#### 重构调度器

``` C
static struct proc* pick_next(ListNode *rq_head)
{
    _for_in_list_skip_head(rq_node, rq_head)
    {
        auto sch_info = container_of(rq_node, struct schinfo, rq);
        if (sch_info->is_container)
        {
            auto container = container_of(sch_info, struct container, schinfo);
            auto proc_in_container = pick_next(&container->schqueue.rq_head);
            if (proc_in_container != cpus[cpuid()].sched.idle)
            {
                _move_to_list_tail(rq_head, &container->schinfo.rq);
                return proc_in_container;
            }
        }
        else
        {
            auto proc = container_of(sch_info, struct proc, schinfo);
            if (proc->state == RUNNABLE)
            {
                _move_to_list_tail(rq_head, &proc->schinfo.rq);
                return proc;
            }
        }
    }
    return cpus[cpuid()].sched.idle;
}
```

- 调度算法基于时间片轮转
- 由于在同一个container内，process与container具有相同的权重，因此当container内的进程被pick时，container应该移至队列的末尾
- 为了避免process因为RUNNING被跳过导致的其与container被调度概率不同的问题，统一在调度开始时就将进程移至末尾（原本process在时间片使用完后才在`update_this_state`方法中移至末尾），这样能**尽可能**减少process被跳过的情况
  - 如截图所示，该调度方法能较好得符合测试预期结果
  - 由于未在根本上解决被调度概率不同的问题，因此此调度算法仍有缺陷。在测试代码中，由于root container内的进程数大于4，因此及时将被调度的进程移至末尾可以保证概率相同，结果符合预期；若root container内的进程较少且存在子container，例如，1个procee与1个container（有多个子process），那么在4核情况下，container的权重可能超过process。（仅在root container的队列元素数量小于4时可能发生）
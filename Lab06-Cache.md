# OS Lab6 实验报告

严洪钧 20302010015

---



## 运行效果展示

#### 通过测试截图

![image-20221114214227599](/Users/jasonyan/Library/Application Support/typora-user-images/image-20221114214227599.png)

![image-20221114214314937](/Users/jasonyan/Library/Application Support/typora-user-images/image-20221114214314937.png)



## 实现思路和创新点



#### 获取与释放

cache_acquire() :

- 检查`block_no`是否在cache_list中。
- 若存在，则取cache_list中已获取的块，同时将其移至队列首部；
  否则kalloc新的块并`device_read`对应数据，将其插入cache_list首部。
- 将块标记为`acquired`，获取块的锁。
- 检查cache个数是否超过了“软限制”。
- **循环**（可能超出限制若干个，为确保块个数能快速回到限制内，因此要循环判断，而不是只判断一次）直至个数满足限制或发现要移除的块被`pinned`或`acquired`。

cache_release() :

- 释放块的锁。
- 检查是否还有其他进程等待acquire（通过检查信号量是否小于0）。
- 若没有，将`acquired`设为false。



#### 事务

```C++
struct LOG {
    /* data */
    SpinLock lock;
    Semaphore op_valid;
    Semaphore commit_finish;
    u64 unresolved_op_cnt;
    u64 allocated_blocks;
} log;
```

cache_begin_op() :

- 循环检查log块数是否能够再增加一个事务。
- 若不能，等待信号量`op_valid`；
  若能，跳出循环。
- `unresolved_op_cnt ++`，`allocated_blocks += OP_MAX_NUM_BLOCKS`

cache_end_op() :

- `unresolved_op_cnt --`，`allocated_blocks -= ctx->rm`
- 根据`unresolved_op_cnt`判断是否还有事务未结束

- 若还有未结束的事务，生产一个`op_valid`信号量（因为至多只能再增加一个新事务），等待`commit_finish`信号量后再返回（不能提前返回）；
  若所有事务结束，开始提交所有事务：
  - 先将内容写入内存中的log header
  - 将内存中的log header写入sd
  - 将log中的数据写入对应的块
  - 生产所有信号量`commit_finish`
  - 生产所有信号量`op_valid`



#### 块分配与回收

cache_alloc() :

- 枚举位图块下标`bitmap_block_index`，
  范围 0 ～ `(sblock->num_blocks + BIT_PER_BLOCK - 1) / BIT_PER_BLOCK`。
- 枚举位图块内偏移`bitmap_bit_offset`，
  范围 0 ～ `BIT_PER_BLOCK`。
- 判断对应位是否为0
- 为0则将其置1并更新位图块，同时初始化并返回对应块；
  不为0则继续遍历。

cache_free() :

- 类似cache_aclloc()，计算`bitmap_block_index`与`bitmap_bit_offset`。
- 获取对应的位图块，修改对应位，重新写回。
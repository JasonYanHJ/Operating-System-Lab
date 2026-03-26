# OS Lab9 实验报告

严洪钧 20302010015

---



## 运行效果展示

#### 通过测试截图

![image-20230105054929372](/Users/jasonyan/Library/Application Support/typora-user-images/image-20230105054929372.png)



## 实现思路和创新点



### 实现思路

#### inode_alloc

- 遍历所有inode序号，获取磁盘上的`InodeEntry`信息
- 根据`entry->type == INODE_INVALID`找到可分配的inode
- 修改type、与磁盘同步、返回其inode序号

#### inode_get

- 遍历inode列表，查找inode_no对应的inode是否已经被缓存
- 如果存在，引用计数加1，返回内存中的inode
- 如果不存在，分配新的inode并插入到inode列表（并发细节在下部分讲述）

#### inode_clear

- 释放direct blocks
- 如果indirect有值，释放indirect blocks
- inode entry的num_bytes重设为0，并同步到磁盘

#### inode_put

- inode引用计数减1
- `inode->rc.count == 0 && inode->entry.num_links == 0`时，调用`inode_clear`清除数据，同时清楚磁盘inode_block上的entry记录
- 引用计数为0时，将inode从inode列表中移除

#### inode_map

- 根据offset得到对应的index
- 根据index的大小，在direct blocks区域或indirect blocks区域返回块号
- 未分配时应注意分配块

#### inode_read、inode_write

- 在读/写范围内遍历读取/写入
- 每次遍历时，从offset开始读/写，一次读/写`MIN(BLOCK_SIZE - offset % BLOCK_SIZE, count - cnt)`字节，并使offset自增该值
- write时注意更新num_bytes并同步到磁盘

#### inode_lookup

- offset从0开始按`sizeof(DirEntry)`步长遍历到`entry->num_bytes`
- 每次遍历时，读取offset对应的DirEntry
- 跳过inode_no为0的DirEntry
  - 将目录的所有目录项设计为一个稀疏的数组（但尾部一定有值）
  - inode_no为0的DirEntry代表此处实际没有目录项
  - `entry->num_bytes`指的是稀疏数组的长度，而非其中目录项的有效长度
- 比较目录名称，符合则返回

#### inode_insert

- 首先调用`inode_lookup`检查目录名是否重复，重复则直接返回-1
- offset从0开始按`sizeof(DirEntry)`步长遍历到`entry->num_bytes`
- 每次遍历时，读取offset对应的DirEntry，inode_no为0则跳出循环，代表从稀疏数组中找到了一处空位
  - 若没有提前跳出循环，循环结束后的offset指向数组的末尾，将在末尾添加一项
- 调用`inode_write`更新或添加所需项

#### inode_remove

- 首先调用`inode_write`将index所指的目录项清除
- 判断是否清除了稀疏数组的尾部，如果是，则更新稀疏数组的长度
  - 由于是稀疏数组，清除尾部后还可能有连续的空隙，需要一并减少



### **并发细节**

首先，所有对内存中inode列表的读取、更新，以及对inode引用的更改，都在`static SpinLock lock`的保护下执行。

其次，所有需要访问或更改inode数据的操作（即涉及`inode->entry`的操作），都被要求由调用方取得inode自己的`SleepLock lock`后才能执行。

通过以上两点约束可以较好地避免并发问题，但是针对`inode_get`方法，需要注意以下细节：

- inode_get首先检查内存里的inode列表是否已经缓存了inode_no对应的inode
  - 需要首先取得`static SpinLock lock`（这已经由上述第一点要求约束）
- 检查完inode列表后，若没有被缓存，需要分配并从磁盘读取inode；但在inode被插入inode列表前，不能释放`static SpinLock lock`
  - 若检查完后释放了该锁，则在该进程分配并从磁盘读取inode，接着再将其插入inode列表的间隙中，其他进程有可能也用相同的inode_no调用了`inode_get`，此时这个进程也不会从inode列表中找到对应的inode，因此也会开始分配并从磁盘读取inode，这会导致最后有两个重复的inode被加进inode列表
- 当从磁盘读取inode时，应当释放`static SpinLock lock`
  - 这是因为磁盘读取可能会使进程进入睡眠，应当避免带着自旋锁进入长时睡眠
- 结合上述两条特殊约束，得出顺序：检查inode列表无缓存 ----> 分配inode并插入inode列表 ----> 释放`static SpinLock lock` ----> 从磁盘同步inode
- 这将导致新的问题：未同步完的inode（即entry还没同步）可能被其他进程提前获取（因为已经插入了inode列表，并且因为不能带锁睡眠，此时没有`static SpinLock lock`保护）
  - 此时就需要inode自身的`SleepLock lock`进行保护
  - 由最开始叙述的第二点，所有涉及entry的操作都要取得inode自己的睡眠锁；因而从磁盘同步inode前，只要抢先占取inode的睡眠锁，即便未同步完的inode被其他进程提前`inode_get`到，在执行危险操作时也必须等待同步完成才能取得睡眠锁继续执行
  - 需要先获取睡眠锁再释放自旋锁来完全消除时间间隙（注意到此时刚分配了新的inode，因此一定可以立刻获取睡眠锁，不会带锁睡眠）

最终`inode_get`的实现如下，注释给出了必要的解释：

```C
static Inode* inode_get(usize inode_no) {
    // if inode is already cached, increase ref by 1 and return

    _for_in_list_skip_head(node, &head) {
        Inode *inode = container_of(node, Inode, node);
        if (inode->inode_no == inode_no) {
            _increment_rc(&inode->rc);
            _release_spinlock(&lock);
            return inode;
        }
    }

    // else init a new in-memrey inode and then read from disk

    Inode *inode = kalloc(sizeof(Inode));
    init_inode(inode);
    inode->inode_no = inode_no;
    _increment_rc(&inode->rc);
    // insert into list first
    // otherwise, another thread may insert a duplicated one
    _insert_into_list(&head, &inode->node);

    // release the spinlock
    // to avoid sleep with the spinlock
    inode_lock(inode);
    _release_spinlock(&lock);
    inode_sync(NULL, inode, false);
    inode_unlock(inode);

    return inode;
}
```



## 思考题

要想存储更多的二进制数据：

- 可以使用一个bitmap标记每个addr是直接地址或间接地址，而不是直接定死了只有一个间接地址，如此便可以通过标记更多间接地址来存储更多数据（但仍然是两层结构，数据大小仍有上限）

- 或者将`IndirectBlock`结构体的最后一项地址看作是一个进一步嵌套的indirect addr，这样可以拥有理论上无限层地址表
- 也可以像页目录那样存储数据

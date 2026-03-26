# OS Lab5 实验报告

严洪钧 20302010015

---



## 运行效果展示

#### 通过测试截图

![image-20221026165828855](/Users/jasonyan/Library/Application Support/typora-user-images/image-20221026165828855.png)



## 解析 MBR 获得第二分区起始块的 LBA 和分区大小

`collect_MBR`实现如下，在rest init中调用以获取信息

```C
static void collect_MBR() {
    static buf b;
    b.flags = 0;
    b.blockno = 0;
    sdrw(&b);
    LBA = *(u32*)(&b.data[0x1ce + 0x8]);
    NSP = *(u32*)(&b.data[0x1ce + 0xc]);
    printk("LBA: %d, NSP: %d\n", LBA, NSP);
}
```



## 实现思路和创新点

- 在`buf.h`中，为buf结构体添加`ListNode queueNode`，并在`sd.c`中申明buf队列`static Queue sdQueue`，使得每个buf请求能够入队出队

- 根据`API Reference`中init部分相关描述，块设备的初始化应在rest init中完成。因此`sd_init`、`sd_test`的调用位置如下所示

  ```C
  define_rest_init(sd) {
      queue_init(&sdQueue);
      init_sem(&sdDone, 0);
      sd_init();
      collect_MBR();
  }
  ```

  

  ```C
  NO_RETURN void kernel_entry() {
      printk("hello world %d\n", (int)sizeof(struct proc));
  
      // proc_test();
      // vm_test();
      // user_proc_test();
      
      do_rest_init();
  
      sd_test();
  
      while (1)
          yield();
  }
  ```

  

- `sdrw`、`sd_intr`按照文档中流程图的步骤实现
- MBR的解析已在前一部分中展示

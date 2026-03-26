# OS Lab10 实验报告

严洪钧 20302010015

---



## 功能实现

- 基础功能：均实现，能够启动shell并在console中输入、执行、输出

  - 特别地，由于Ctrl+C结束进程不能直接kill thisproc，需要sh进程的参与。
    程序中采用一些特殊办法来walk around：

    - 在pid的分配与回收时进行特判，保证shell进程始终被分配到pid = 3

      ```C
      // when shell is killed, a new shell will restart at once
      // insert shell pid into list head so that shell's pid is always 3
      if (pid == 3)
        	_insert_into_list(&available_pids, &pid_node->node);
      else
        	_insert_into_list_tail(&available_pids, &pid_node->node);
      ```

    - 在读取到Ctrl+C时，首先kill所有pid > 3的进程，最后kill(3)

      ```C
      case C('C'): {
        	// assumes shell's pid is always 3
        	for (int i = 4; i < 128; i++)
        	  	ASSERT(kill(i) != 1);
        	ASSERT(kill(3) == 0);
        	break;
      }
      ```

- 用户程序：实现cat、mkdir

- 额外功能：实现pipe相关功能，在`usertests`中加入pipe相关的测试代码，成功执行并通过

  - 添加的测试代码如下，能够打印"test for pipe ok"说明pipe功能正常

    ```C
    void pipetest(void)
    {
        pid_t pid;
        char buf[1024];
        int fd[2];
        char *p = "test for pipe ok\n";
        
        if (pipe(fd) == -1) 
            printf("pipe\n");
     
        pid = fork();
        if (pid < 0) {
            printf("fork err\n");
        } else if (pid == 0) {
            close(fd[1]);
            int len = read(fd[0], buf, sizeof(buf));
            write(STDOUT_FILENO, buf, len);
            close(fd[0]);
        } else {
            close(fd[0]);
            write(fd[1], p, strlen(p));
            wait(NULL);
            close(fd[1]);
        }
    }
    ```

    

## 运行效果展示

### usertests

![image-20230123025332282](/Users/jasonyan/Library/Application Support/typora-user-images/image-20230123025332282.png)



### ls & mkdir & cd

![image-20230123025536705](/Users/jasonyan/Library/Application Support/typora-user-images/image-20230123025536705.png)

![image-20230123025658278](/Users/jasonyan/Library/Application Support/typora-user-images/image-20230123025658278.png)



### echo & cat

![image-20230123030154899](/Users/jasonyan/Library/Application Support/typora-user-images/image-20230123030154899.png)

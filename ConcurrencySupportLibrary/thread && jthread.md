## 1. thread 内部结构

```cpp
class thread
{
    private:
    	void* _Hanlde;     //线程句柄.
    	unsigned int _Id;  //线程ID
}
```

在MSVC中 `sizeof(std::thread) == 16` .

- handle， 线程句柄，指针类型, 8字节
- _Id, 线程ID, unsigned int， 4个字节



因为C++结构体的内存对齐, 所有sizeof(thread) = 16.

下面是MSVC中thread类的唯一私有成员变量, 其它的都是成员函数.

<img src="./assets/image-20260712220929411.png" width="60%"/>

## 2. 成员函数

### 2.1 hardware_concurrency()

- 返回系统支持的**并发执行线程数量的提示值(Hint)**.又可能返回0.

- 这个提示值其实是CPU逻辑处理器的数量.

```cpp
unsigned int Count = std::max(1u, std::thread::hardware_concurrency);
```

### 2.2 join() && detach()



- join: 阻塞主线程，等待子线程执行结束.
- detach: 将线程分离, 让它在后台运行 



MSVC的源码思想:

```cpp
void join()
{
    WaitForSingleObject(
        _Handle,
        INFINITE);

    CloseHandle(_Handle);

    _Handle = nullptr;
}
```

根据上面的代码, join函数里面等待线程结束, 并且关闭线程句柄, Handle也置为0. 所以一个线程不能join两次.

在join之前需要判断, 是否可以join

```cpp
if(t1.joinable())
    t1.join();
```



现代CPP不会去detach, 一般都要join.





### 2.3 析构函数

MSVC关于thread的析构函数大致是这样.

```cpp
~thread()
{
    if (joinable())
    {
        std::terminate();
    }
}
```

如果一个线程正在运行， 执行terminate. 会导致进程崩溃退出. 所以一定要join. 



### 2.3 其它辅助函数



```cpp
std::this_thread::get_id()； //返回当前线程ID
std::this_thread::sleep_for(std::chrono::seconds(3));  //当前线程睡眠3s
```





## 3. 一些UB行为














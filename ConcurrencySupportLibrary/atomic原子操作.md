## 1. 定义

\<atomic>头文件是C++11引入标准库头文件, 它提供了原子操作 atomic operations. 主要用于多线程环境下安全的访问共享数据.而不需要使用互斥锁mutex.



```cpp
template<typename T>

```

执行结果

```cpp
count = 20000
value = 17533
```





## 2. atomic的成员函数

### 2.1 原子读 load

load读取是线程安全的.

```cpp
std::atomic<int> count = 100;

int value = count.load();  //value=100;
```

### 2.2 原子写 store

store 写入不会发生数据竞争

```cpp
std::atomic<int> count;

count.store(13); // count = 13 
```

### 2.3 交换 exchange

交换过程不会被打断.

```cpp
std::atomic<int> value = 11;

int old = value.exchange(13);
```

执行完后, old=11, value=13;

### 2.4 比较交换 compare_exchange_strong

```cpp
std::atomic<int> value = 10;

int expected = 10;

value.compare_exchange_strong(expected, 20);
```

意思：

如果：

```
value == expected
```

那么：

```
value = 20
```

否则：

失败。
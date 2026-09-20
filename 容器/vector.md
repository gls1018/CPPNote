### 1. 内存布局

通过栈对象来管理堆对象

```cpp
template<typename T>
class vector {
private:
    T* _start;        // 指向数组的第一个元素
    T* _finish;       // 指向最后一个元素的下一个位置
    T* _end_of_storage; // 指向分配内存的末尾
    // ... 其他成员函数
};
```





### 2. 初始化



默认初始化 ： std::vector<int> vec



指定元素个数:  std::vector<int> vec(5)



指定元素个数和初始值: std::vector<int> vec(5, 10)











### 3. 常用接口



- vec.size();       // 返回当前容器中元素的数量.

- vec.capacity();   // 返回的是当前容器可以放下的最大元素的数量.



- vec.data();      // 相当于返回 const T* _start



- vec.reserve(); 





### 4. 注意事项


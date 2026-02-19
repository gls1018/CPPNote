



### 相关接口

**1. 元素访问**

Return reference to the top element in the stack. 

```cpp
reference top();

const_reference top();
```



**2. 容量大小**

```cpp
//return true if stack is empty
bool empty() const;

//return the number of elements in the stack
size_t size() const;
```



**3. 相关操作**

- push
- pop
- top
- push_range
- emplace



**4. 示例**

```cpp
#include <stack>

std::stack<int> s;

s.push(1);

s.push_range()
```





### 示例

#### 1. 括号匹配



#### 2. 字符串翻转


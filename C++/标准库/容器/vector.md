### 1. `resize` 函数
`resize` 函数的作用是改变容器的大小。如果新的大小比当前大小大，容器会在末尾添加元素，这些新元素可以用指定的值初始化，若未指定则使用默认构造函数初始化；要是新的大小比当前大小小，容器会把超出新大小部分的元素移除。
### 2. `assign` 函数
`assign` 函数用于给容器赋予新的内容，它会把容器里现有的元素全部替换掉。`assign` 有两种常见的使用方式：一是指定元素个数和值；二是使用迭代器范围。
```c++
#include <iostream> 
#include <vector> 
int main() 
{ 
std::vector<int> vec = {1, 2, 3}; 
vec.assign(4, 10); // 用 4 个值为 10 的元素替换原有元素 
for (int num : vec) 
{ std::cout << num << " "; } 
std::cout << std::endl; 
std::vector<int> anotherVec = {20, 30, 40}; 
vec.assign(anotherVec.begin(), anotherVec.end()); // 用 anotherVec 的元素替换 vec 的元素 
for (int num : vec) 
{ std::cout << num << " "; } 
std::cout << std::endl; 
return 0; 
}
```
### 3. `reserve` 函数
`reserve` 函数的用途是为容器预留一定的容量，以此避免在后续插入元素时频繁进行内存重新分配。它不会改变容器的大小，仅仅是增加容器的容量。
`reserve` 函数的主要功能是为 `std::vector` 预先分配内存空间，也就是增加容器的容量。它的目的是避免在后续插入元素时频繁进行内存重新分配，从而提升性能。
`reserve` 函数不会改变容器的大小（即 `size()` 方法返回的值），也不会改变容器中已有元素的值。只有在新容量小于当前容量时，`reserve` 函数不会产生任何效果；而当新容量大于当前容量时，它会分配一块更大的内存空间，并把原有的元素复制到新的内存区域，原有元素的值保持不变。
### 总结
- **`resize`**：改变容器的大小，可能会添加或移除元素。
- **`assign`**：替换容器的内容，将原有元素全部替换为新的元素。
- **`reserve`**：为容器预留容量，不改变容器的大小，仅增加容量。
### 4.size()和capacity()
##### 定义与含义
- **`size`**：指的是 `std::vector` 中当前实际存储的元素数量。你可以借助 `size()` 成员函数来获取该值。
- **`capacity`**：表示 `std::vector` 在不重新分配内存的情况下，能够容纳的元素数量。你可以通过 `capacity()` 成员函数来获取这个值。
##### 区别
###### 1. 概念层面
- **`size`**：反映的是容器中已使用的空间大小，也就是当前存储了多少个元素。
- **`capacity`**：体现的是容器预先分配的内存空间大小，即容器在不进行内存重新分配时能够容纳的最大元素数量。
###### 2. 变化情况
- **`size`**：当你向 `std::vector` 中添加或移除元素时，`size` 会随之改变。例如，使用 `push_back()` 方法添加元素，`size` 会增加；使用 `pop_back()` 方法移除元素，`size` 会减小。
- **`capacity`**：`capacity` 不会因为添加或移除元素而实时改变。只有在容器需要存储更多元素，且当前 `capacity` 不足以容纳时，才会重新分配更大的内存空间，此时 `capacity` 会增大。另外，你也可以通过 `reserve()` 方法手动增加 `capacity`。
###### 3. 取值关系
通常情况下，`capacity` 大于或等于 `size`。当 `size` 等于 `capacity` 时，再添加新元素就会触发内存重新分配。

### 5.`std::vector<bool>`
通常不建议使用`std::vector<bool>`，因为它与标准容器的行为不一致，可能导致意外的错误和性能问题。
**替代方案**
- 使用 `std::vector<char>` 或 `std::vector<uint8_t>`。    
- 使用 `std::deque<bool>`。
- 使用 `std::bitset`（如果大小固定）。    
- 使用第三方库。
如果你需要存储布尔值，建议优先选择上述替代方案，以避免 `std::vector<bool>` 带来的问题。
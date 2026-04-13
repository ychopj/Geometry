`unordered_map` 是 C++ 标准库中的一个容器，它基于哈希表实现，用于存储键值对，并且能够根据键快速查找对应的值。
### 构造函数

- **`unordered_map()`**：默认构造函数，创建一个空的 `unordered_map`。

```cpp
#include <unordered_map>
std::unordered_map<int, int> umap;
```
- **`unordered_map(initializer_list<value_type> init)`**：使用初始化列表构造 `unordered_map`

```cpp
#include <unordered_map>
std::unordered_map<int, int> umap = {{1, 10}, {2, 20}};
```

### 迭代器相关函数

- **`begin()`**：返回指向 `unordered_map` 起始位置的迭代器。
```cpp
#include <iostream>
#include <unordered_map>
std::unordered_map<int, int> umap = {{1, 10}, {2, 20}};
auto it = umap.begin();
```
- **`end()`**：返回指向 `unordered_map` 末尾位置的下一个位置的迭代器。
```cpp
#include <iostream>
#include <unordered_map>
std::unordered_map<int, int> umap = {{1, 10}, {2, 20}};
for (auto it = umap.begin(); it != umap.end(); ++it) {
    std::cout << it->first << ": " << it->second << std::endl;
}
```
### 容量相关函数

- **`empty()`**：判断 `unordered_map` 是否为空。
```cpp
#include <iostream>
#include <unordered_map>
std::unordered_map<int, int> umap;
if (umap.empty()) {
    std::cout << "unordered_map is empty." << std::endl;
}
```

- **`size()`**：返回 `unordered_map` 中元素的数量。

```cpp
#include <iostream>
#include <unordered_map>
std::unordered_map<int, int> umap = {{1, 10}, {2, 20}};
std::cout << "Size of unordered_map: " << umap.size() << std::endl;
```

### 元素访问函数

- **`operator[]`**：通过键访问或插入元素。若键不存在，则插入该键并将对应的值初始化为默认值。

```cpp
#include <iostream>
#include <unordered_map>
std::unordered_map<int, int> umap;
umap[1] = 10;
std::cout << umap[1] << std::endl;
```

- **`at()`**：通过键访问元素，若键不存在则抛出 `std::out_of_range` 异常。

```cpp
#include <iostream>
#include <unordered_map>
std::unordered_map<int, int> umap = {{1, 10}};
try {
    std::cout << umap.at(1) << std::endl;
} catch (const std::out_of_range& e) {
    std::cout << e.what() << std::endl;
}
```

### 元素修改函数

- **`insert()`**：插入键值对。
```cpp
#include <iostream>
#include <unordered_map>
std::unordered_map<int, int> umap;
umap.insert({1, 10});
```
- **`erase()`**：删除指定键的元素。
```cpp
#include <iostream>
#include <unordered_map>
std::unordered_map<int, int> umap = {{1, 10}, {2, 20}};
umap.erase(1);
```
- **`clear()`**：清空 `unordered_map` 中的所有元素。
```cpp
#include <iostream>
#include <unordered_map>
std::unordered_map<int, int> umap = {{1, 10}, {2, 20}};
umap.clear();
```
### 查找函数
- **`find()`**：查找指定键的元素，若找到则返回指向该元素的迭代器，否则返回 `end()`。
```cpp
#include <iostream>
#include <unordered_map>
std::unordered_map<int, int> umap = {{1, 10}, {2, 20}};
auto it = umap.find(1);
if (it != umap.end()) {
    std::cout << it->first << ": " << it->second << std::endl;
}
```
- **`count()`**：返回指定键的元素的数量，由于 `unordered_map` 中键是唯一的，因此返回值只能是 0 或 1。
```cpp
#include <iostream>
#include <unordered_map>
std::unordered_map<int, int> umap = {{1, 10}, {2, 20}};
std::cout << "Count of key 1: " << umap.count(1) << std::endl;
```

### 哈希策略相关函数
- **`rehash()`**：设置 `unordered_map` 的桶数为不小于指定值的最小质数，并重新哈希所有元素。
```cpp
#include <unordered_map>
std::unordered_map<int, int> umap;
umap.rehash(10);
```
- **`reserve()`**：请求 `unordered_map` 保留至少能容纳指定数量元素的空间。
```cpp
#include <unordered_map>
std::unordered_map<int, int> umap;
umap.reserve(10);
```
这些是 `unordered_map` 中比较常用的函数，在实际应用中，你可依据具体需求选用合适的函数
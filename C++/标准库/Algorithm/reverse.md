### `reverse()`
`std::reverse` 是 C++ 标准库 `<algorithm>` 头文件中提供的一个算法，用于反转指定范围内元素的顺序。它适用于支持双向迭代器的容器.
要反转一个 `std::vector` 中所有元素的顺序，可以使用标准库中的 `std::reverse` 算法。具体步骤如下：
1. **包含头文件**：确保包含 `<algorithm>` 头文件以使用 `std::reverse`。
2. **调用函数**：使用 `std::reverse`，并传入向量的起始和结束迭代器。
**示例代码**：

```C++
#include <vector>
#include <algorithm> // 必须包含此头文件

int main() {
    std::vector<int> v = {1, 2, 3, 4, 5};
    
    // 反转向量中的所有元素
    std::reverse(v.begin(), v.end());
    
    // 此时 v 的内容变为 {5, 4, 3, 2, 1}
    return 0;
}
```

**解释**：
- **`std::reverse`** 是一个泛型算法，接受两个迭代器参数，表示要反转的范围（左闭右开区间）。
- **`v.begin()`** 和 **`v.end()`** 分别指向向量的第一个元素和末尾（最后一个元素的下一个位置），因此 `std::reverse(v.begin(), v.end())` 会反转整个向量。
- 时间复杂度为 **O(n)**，其中 n 是元素数量，每个元素被交换一次。
这种方法简洁高效，适用于所有标准容器（如 `vector`、`list`、`deque` 等）。

### 不支持的容器

像 `std::unordered_set`、`std::unordered_map` 这类基于哈希表实现的容器，由于它们不保证元素的顺序，并且只提供前向迭代器，不支持双向迭代，所以不能使用 `std::reverse`。同样，`std::stack`、`std::queue` 和 `std::priority_queue` 作为容器适配器，它们本身的接口设计不允许直接对元素进行顺序反转操作，因此也不支持 `std::reverse`。
总结来说，只要容器提供双向迭代器，就可以使用 `std::reverse` 来反转元素顺序。
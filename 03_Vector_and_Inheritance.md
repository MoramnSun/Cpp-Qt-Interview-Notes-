# 03. C++ 核心机制：Vector 容器与类的继承

> **学习目标：** 掌握最常用的动态数组 vector 的用法，深刻理解面向对象的核心——“继承”，并搞懂 Qt 窗口底层的认爹机制。

## 一、 STL 标准模板库：`std::vector` (动态数组)

**核心概念：** 
传统的 C++ 数组大小是固定的（比如 `int arr[10]`），而 `vector` 是一个**能自动扩容的“弹簧数组”**。塞的数据越多，它自己会自动向操作系统申请更大的连续内存。

### 1. 核心实战代码
```cpp
#include <vector>
#include <iostream>

using namespace std;

void testVector() {
    // 1. 创建一个装 int 的动态数组
    vector<int> v;

    // 2. 尾部插入数据 (极高频使用)
    v.push_back(10);
    v.push_back(20);
    v.push_back(30);

    // 3. 获取数组里元素的个数
    cout << "当前元素个数：" << v.size() << endl; // 输出 3

    // 4. 遍历数组
    for (int i = 0; i < v.size(); i++) {
        cout << v[i] << " "; // 像普通数组一样用中括号访问
    }

    // 5. 清空数组
    v.clear(); 
}

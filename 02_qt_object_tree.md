# 02. Qt 基础窗口、QPushButton 与 对象树机制

> **学习目标：** 掌握基础窗口属性设置、按钮的创建方式，并深刻理解 Qt 的核心内存回收机制（对象树）。

## 一、 窗口基础设置
在 `MainWindow` 的构造函数中，可以直接通过 `this->` 调用父类 `QWidget` 的方法来设置当前窗口：
- `this->setWindowTitle("标题");` ：设置窗口顶部的标题。
- `this->resize(600, 400);` ：重置窗口大小（用户运行后**可以**用鼠标拉伸放大缩小）。
- `this->setFixedSize(600, 600);` ：设置固定窗口大小（用户运行后**无法**拉伸改变大小）。

## 二、 QPushButton 的创建与属性
**前提：** 必须包含头文件 `#include <QPushButton>`

### 1. 两种创建方式的区别
- **方式一（推荐，一步到位）：** 
  `QPushButton *btn = new QPushButton("按钮文字", this);`
  直接在堆区创建，并同时指定父对象为当前窗口（`this`）。
- **方式二（分步设置）：** 
  `QPushButton *btn2 = new QPushButton();`
  `btn2->setParent(this);`
  先创建对象，再通过 `setParent()` 认爹。

### 2. 常用属性设置
- `button->setText("yes");` ：修改按钮上的文字。
- `button->move(50, 50);` ：移动按钮的位置（基于 Qt 坐标系）。
- `button->setFixedSize(50, 300);` ：设置按钮的固定长宽。
- `button->show();` ：显示按钮（注：如果创建时已经指定了父对象 `this`，按钮会随父窗口自动显示，这句可以省略）。

## 三、 🌟 核心考点：Qt 坐标系
- **原点 (0, 0)：** 位于父窗口的**左上角**。
- **X 轴：** 向**右**递增。
- **Y 轴：** 向**下**递增。

## 四、 🌟 终极面试考点：对象树（Object Tree）
**面试官问：** “在 Qt 里 new 出来的控件，为什么不需要手动 delete？”
**标准回答：**
1. Qt 拥有一套**半自动的内存回收机制**，也就是“对象树”。
2. 当我们使用 `new` 创建一个继承自 `QObject` 的控件时，只要给它指定了**父对象**（比如传了 `this`）。
3. 这个子对象就会被挂载到父对象的“对象树”节点上。
4. **当父对象被销毁（析构）时，Qt 的底层会自动遍历这棵树，把上面挂着的所有子对象统统 `delete` 掉。**
5. **优点：** 极大简化了 C++ 内存管理，有效防止了内存泄漏。

---

## 五、 实战代码存档

```cpp
#include "mainwindow.h"
#include "ui_mainwindow.h"
#include <QPushButton> // 必须引入按钮头文件

MainWindow::MainWindow(QWidget *parent)
    : QMainWindow(parent), ui(new Ui::MainWindow)
{
    ui->setupUi(this);
    
    // 1. 设置主窗口
    this->setWindowTitle("元神牛逼");
    this->resize(600, 400); 
    // this->setFixedSize(600,600); // 如果不想让用户放大缩小，用这个
    
    // 2. 创建按钮并挂载到对象树上（传 this）
    QPushButton *button = new QPushButton("确定", this);
    
    // 3. 设置按钮属性
    button->setText("yes");          // 重新设置文字
    button->move(50, 50);            // 移动到 x:50, y:50 的位置
    button->setFixedSize(50, 300);   // 设置按钮变成一个瘦高的长条
    
    // button->show(); // 因为已经指定了 this，父窗口显示时它会自动显示，此句可省略
}

MainWindow::~MainWindow()
{
    delete ui;
    // 不需要写 delete button; 对象树会自动帮我们回收！
}

# Gleam Hello World

## 简介

本 Demo 展示 Gleam 语言的最基础用法：Hello World。

Gleam 是一种友好的静态类型编程语言，可以编译为 JavaScript 和 Erlang，专为构建类型安全、可扩展的系统而设计。

## 基本原理

Gleam 是一种函数式编程语言，具有以下特点：

- **静态类型** - 编译时检查类型，减少运行时错误
- **类型推导** - 无需显式标注类型，编译器会自动推导
- **模式匹配** - 强大的模式匹配功能
- **管道操作** - 使用 `|>` 进行函数组合

## 启动和使用

### 环境要求

- Gleam 1.0+
- Erlang（运行 Erlang 目标时需要）
- Node.js（运行 JavaScript 目标时需要）

### 安装 Gleam

```bash
# macOS
brew install gleam

# Linux
curl -L https://gleam.run/static/install.sh | sh

# Windows
winget install Gleam.Gleam
```

### 安装和运行

```bash
# 安装依赖
gleam deps download

# 运行
gleam run
```

## 教程

### 什么是 Gleam？

Gleam 由 Luis C. 创建于 2016 年，目标是成为一种：
- 类型安全
- 易于学习
- 适合构建可靠系统的编程语言

Gleam 可以编译为两种目标：
- **JavaScript** - 用于 Web 前端和后端
- **Erlang/OTP** - 用于构建高并发、高可用的后端服务

### 为什么选择 Gleam？

| 特性 | 优势 |
|------|------|
| 静态类型 | 减少 bug，提高代码可靠性 |
| 模式匹配 | 处理复杂数据结构更优雅 |
| 管道操作 | 代码可读性更好 |
| 跨平台 | 可编译为 JavaScript 或 Erlang |
| 类型系统 | 强大且友好，避免 null 异常 |

### 第一个 Gleam 程序

Gleam 程序的入口是 `main` 函数：

```gleam
pub fn main() -> Nil {
  // 你的代码
}
```

注意：Gleam 中函数的返回值通过最后的表达式隐式返回，不需要 `return` 关键字。

### 输出字符串

使用 `gleam/io` 模块的 `println` 函数：

```gleam
import gleam/io

io.println("Hello, World!")
```

`io.println` 会打印字符串并自动换行。

## 关键代码详解

```gleam
import gleam/io

pub fn main() -> Nil {
  io.println("Hello from hello_world!")
}
```

### 第 1 行：`import gleam/io`

导入 Gleam 标准库中的 IO 模块。Gleam 使用模块化设计，所有功能都封装在模块中。

### 第 2 行：`pub fn main() -> Nil`

- `pub` 表示这是一个公开函数，可以被外部模块调用
- `fn` 是定义函数的关键字
- `main` 是函数名，Gleam 程序的入口
- `-> Nil` 表示返回类型是 `Nil`，即空类型，相当于其他语言中的 `void`

### 第 3 行：`io.println("Hello from hello_world!")`

调用 `io` 模块的 `println` 函数打印字符串。在 Gleam 中，调用模块函数的语法是 `模块名.函数名(参数)`。

## 总结

本 Demo 展示了 Gleam 最基础的结构：
- 导入模块 (`import`)
- 定义函数 (`fn`)
- 类型标注 (`-> Nil`)
- 输出内容 (`io.println`)

这是学习任何编程语言的第一步！

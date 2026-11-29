# 第 32 章 项目和模块（第五部分 实用设施）

::: tip 一句话结论
把项目想成一个**玩具箱**：箱子上贴的清单是包（`Cargo.toml`），箱子里每一套能单独拼好的积木是 crate，每套积木里分类用的小格子是模块。
:::

Rust 用包、crate 和模块三个层次组织项目：

| 层次 | 作用 |
| --- | --- |
| Cargo 包（package） | 由 `Cargo.toml` 描述，管理依赖和编译目标 |
| crate | 独立编译单元，例如库或二进制；一个包可以有多个 crate |
| 模块（module） | crate 内部的命名空间，组织代码和限制可见性 |

crate 之间不能循环依赖；同一个 crate 内，两个模块可以互相引用对方可见的项。一个模块也可以分布在多个文件中，因此不能把单个 `.rs` 文件等同于独立的编译单元。

作为对比，C/C++ 通常把每个 `.c` 或 `.cpp` 文件与它包含的头文件作为一个翻译单元，先各自编译成目标文件，再链接。Rust 则从 crate 根顺着模块声明读取源码：模块怎样拆成文件，是组织源代码的决定，不会把它变成多个 crate。

## 一张图看三层

下面这个包里有两个 crate：一个库（`src/lib.rs`）和一个二进制（`src/main.rs`）。图里有两种箭头，别把它们混在一起：

- **实线**是“crate 依赖 crate”：二进制要用库里的东西，所以先编译库。它由 Cargo 安排。
- **虚线**是“模块里找名字”：在同一个 crate 里，沿着 `crate::garden::plants` 这样的路径一格一格往下找。它由 `mod` 和 `use` 决定。

```mermaid
flowchart TD
    subgraph pkg["包 toy_box（Cargo.toml）"]
        subgraph bin["二进制 crate（src/main.rs）"]
            main["fn main"]
        end
        subgraph lib["库 crate（src/lib.rs）"]
            root["crate 根"] -.-> garden["mod garden"]
            garden -.-> plants["mod plants"]
        end
    end
    bin -->|"依赖：先编译库"| lib
    lib -->|"依赖"| serde["外部 crate：serde"]
```

文字版：一个包 → 两个 crate（库和二进制）→ 库里有 `garden`，`garden` 里有 `plants`；二进制依赖库，库依赖外部的 `serde`。

| 常见的混淆 | 正确说法 |
| --- | --- |
| “一个项目就是一个 crate” | 一个**包**可以有多个 crate：最多一个库，可以有多个二进制 |
| “一个 `.rs` 文件就是一个模块” | 文件要被 `mod` 接进模块树才算数（见 32.3） |
| “写了 `use` 就加了依赖” | 依赖写在 `Cargo.toml`；`use` 只是给已有的名字起个短称呼 |
| “`pub` 了别人就一定能用” | 还要有一条走得通的路径（见 32.3.2） |

## 本章路线

1. [32.1 cargo](./32.1%20cargo.md)：先学四个天天用的命令。
2. [32.2 项目配置](./32.2%20项目配置.md)：读懂清单，管理依赖、版本和工作区。
3. [32.3 模块管理](./32.3%20模块管理.md)：`mod` 装入、`use` 起短名、`pub` 开门。

先用 Cargo 创建和配置包，再看怎样把一个 crate 中的代码组织成模块。

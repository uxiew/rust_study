# Rust 调试

::: tip 一句话结论
程序不听话时，像侦探一样分三步查：**先读线索（报错）→ 再问证人（把值打印出来）→ 最后才到现场蹲守（断点）**。大多数问题在前两步就能解决。
:::

```mermaid
flowchart TD
    bug["程序不对劲"] --> kind{"哪一种不对劲？"}
    kind -->|"编译不过"| s1["第 1 步：读报错<br/>是什么、在哪里、怎么改"]
    kind -->|"能运行，但崩溃（panic）"| bt["看 panic 信息里的文件和行号<br/>需要时加 RUST_BACKTRACE=1"]
    kind -->|"能运行，结果不对"| s2["第 2 步：打印值<br/>dbg! / eprintln!"]
    bt --> s2
    s2 --> found{"找到了吗？"}
    found -->|"找到了"| fix["改代码，再加一个测试防止重犯"]
    found -->|"还没有"| s3["第 3 步：断点调试<br/>编辑器的调试按钮，或 rust-gdb / rust-lldb"]
    s3 --> fix
```

## 第 1 步：读报错

编译器的报错和警告是最便宜的线索。读法见 [35.3 读懂警告](../第%2035%20章%20文档和测试/35.3%20读懂警告.md)：是什么、在哪里、怎么改。带编号的错误可以用 `rustc --explain E0382` 这样的命令看详细解释。

程序运行时崩溃（panic）也会留下线索：

```text
thread 'main' panicked at src/main.rs:3:20:
index out of bounds: the len is 3 but the index is 7
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
```

第一行给出**文件、行号、列号**，第二行说出了什么事。照着最后一行的提示运行 `RUST_BACKTRACE=1 cargo run`，还能看到“是谁调用了谁”的一长串调用栈；从上往下找到第一个属于你自己代码的位置即可。

## 第 2 步：把值打印出来

怀疑哪个值不对，就把它打印出来看。`dbg!` 是专门为此准备的宏：

```rust
fn average(scores: &[u32]) -> u32 {
    let total: u32 = scores.iter().sum();
    let count = dbg!(scores.len()) as u32; // 打印表达式和它的值，再把值原样交回
    dbg!(total) / count
}

fn main() {
    let result = average(&[90, 80, 70]);
    dbg!(result);
}
```

运行后在**标准错误**里看到（行号对应你的文件）：

```text
[src/main.rs:3:17] scores.len() = 3
[src/main.rs:4:5] total = 240
[src/main.rs:9:5] result = 80
```

| 工具 | 输出到 | 特点 |
| --- | --- | --- |
| `dbg!(表达式)` | 标准错误 | 自动带上文件、行号和表达式原文；返回值本身，可以直接套在表达式外面 |
| `eprintln!("{x:?}")` | 标准错误 | 自己决定格式；不会和程序的正常输出混在一起 |
| `println!("{x:#?}")` | 标准输出 | `#?` 把结构体分行缩进打印，适合看大的数据 |

要打印自己定义的类型，先给它加上 `#[derive(Debug)]`。排查完记得把 `dbg!` 删掉——它在发布构建里**不会**自动消失。

## 第 3 步：断点调试

打印不够用时（比如想一步一步看循环里每个变量怎么变），再用调试器。**断点**就是在某一行按下暂停键：程序跑到那里停住，你可以查看所有变量，然后一行一行往下走。

- **在编辑器里**：VS Code 安装 rust-analyzer 后，`main` 函数和测试上方会出现 “Debug” 按钮；它需要配合一个调试器扩展（如 CodeLLDB，属于第三方扩展）。在行号左边点一下就是下断点。
- **在命令行里**：rustup 安装的工具链自带 `rust-gdb` 和 `rust-lldb` 两个包装脚本，它们会启动系统里已安装的 GDB 或 LLDB，并加载让 `Vec`、`String` 等类型显示得更好看的设置。

```sh
cargo build                      # 调试构建默认带调试信息
rust-gdb target/debug/my-app     # 或 rust-lldb target/debug/my-app
```

进入 GDB 后最常用的几条命令（LLDB 的命令名略有不同）：

| GDB 命令 | 作用 |
| --- | --- |
| `break main.rs:4` | 在第 4 行下断点 |
| `run` | 开始运行，直到遇到断点 |
| `next` / `step` | 走一行（不进入函数 / 进入函数） |
| `print total` | 查看变量的值 |
| `backtrace` | 查看调用栈 |
| `continue` | 继续运行到下一个断点 |

要用调试构建（`cargo build`，不加 `--release`）来调试：发布构建经过优化，变量可能被合并或消掉，单步时会跳来跳去。

## 这些不属于“调试器”

下面几样常被和调试混在一起，其实各管各的：

| 想做的事 | 用什么 | 在哪里讲 |
| --- | --- | --- |
| 看宏展开后的代码 | `cargo expand`（第三方工具，需要 Nightly 工具链）或编辑器的“展开宏”功能 | 宏相关章节 |
| 检查 `unsafe` 代码有没有未定义行为 | Miri（只在 Nightly 提供） | [核心工具](./核心工具.md) |
| 改完自动重新检查 | bacon 等 | [开发工具](./开发工具.md) |

## 参考

- [标准库文档：`dbg!`](https://doc.rust-lang.org/1.100.1/std/macro.dbg.html)
- [rustc book：调试信息相关选项](https://doc.rust-lang.org/1.100.1/rustc/codegen-options/index.html#debuginfo)
- [【RUST学习日记】第3课 IDE](https://developer.aliyun.com/article/1129718)（非官方文章，内容可能已过时）

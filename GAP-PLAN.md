# Rust 初学者缺口盘点与并行修订计划

调研基线：`origin/main` / `76d056d`。核对截止：2026-11-29。[官方发布索引](https://blog.rust-lang.org/releases/)和 [Rust 1.100.1 公告](https://blog.rust-lang.org/2026/11/27/Rust-1.100.1/)显示，最新稳定版是 **1.100.1**，不是现有文档所固定的 1.100.0；补丁修复了部分类型无法推断出已有 `Iterator` 实现的回归，不是新增语言功能。另与 `rustup check` 的线上结果交叉校验。后续示例统一以 1.100.1 / Edition 2024 复验，历史源码摘录若仍准确可保留显式的 1.100.0 快照及对应链接。

## 教学原则

- 按“没学过编程”的读者设计，不用前置知识考读者：先问一个生活问题，再用 5–15 行 Rust、写出可观察输出，最后才起术语名。例子一段只教一条规则。不要把高级特性提前塞进第一份程序。
- 优先使用同一个小场景（积木、玩具盒、图书借还、排队）连续演进。状态/时间/所有权流动用小 Mermaid，关系或选型用表格，单张图 3–6 节点并附文字替代。已有准确的图保留，不为了“每篇有图”而重复。
- 大段源码、底层 ABI / unsafe、实验功能放到“进阶（可略过）”或说明框。给“为什么不能这样写”的短反例，标注错误原因并使用现有审计分类；准确的历史解释保留并标为历史。crate 不是项目或 package 的同义词。
- 版次与版本分开标注。不能把已预留关键字写成已稳定语法，也不把 rustc 警告、Cargo 功能、惯用法写成语法。参考 [Rust 2024 Edition Guide](https://doc.rust-lang.org/edition-guide/rust-2024/) 和 [Rust Reference](https://doc.rust-lang.org/1.100.1/reference/)。
- 下表 A＝已有且在核查范围内正确（仍可能难读）；B＝有覆盖但过时、矛盾、仅提及或不够浅显；C＝没有足够覆盖该特性，需补。逐篇表的 A/B 只描述所列主题，不代表页内所有代码或陈述已经证明正确。目录/资源页不强加无关特性。

## 官方版本与项目缺口索引

这是学习者优先清单，不是所有 changelog 条目。链接指向该项稳定或改变的版本；显著的版次限定另列。

| 优先级 / 主题 | 稳定版本与官方依据 | 覆盖与落点 |
| --- | --- | --- |
| 入门语言与标准库 | [1.0](https://doc.rust-lang.org/1.100.1/releases.html#version-100-2015-05-15) | A：第 1–13 章已有绑定、模式、借用、trait、`Option`/`Result`；以 Hello World→收玩具→借玩具组织，避免把 2015 年实现细节当现状。 |
| 错误传播 | `Result` 的 `?` [1.13](https://doc.rust-lang.org/1.100.1/releases.html#version-1130-2016-11-10)；`Option` 的 `?` [1.22](https://doc.rust-lang.org/1.100.1/releases.html#version-1220-2017-11-22)；`main -> Result` [1.26](https://doc.rust-lang.org/1.100.1/releases.html#version-1260-2018-05-10)；`ExitCode` / `Termination` [1.61](https://doc.rust-lang.org/1.100.1/releases.html#version-1610-2022-05-19) | A：33.3/33.4；B：4.3 先画调用者到返回值，再讲退出码；`?` 不是任意类型可重载的稳定扩展点，`Try`/try blocks 不当稳定项，[Try 运算符参考](https://doc.rust-lang.org/reference/expressions/operator-expr.html#the-try-propagation-expression)。 |
| 关联常量；APIT / RPIT | 关联常量 [1.20](https://doc.rust-lang.org/1.100.1/releases.html#version-1200-2017-08-31)；函数的参数/返回位 `impl Trait` [1.26](https://doc.rust-lang.org/1.100.1/releases.html#version-1260-2018-05-10) | A：5.12、23.3；在 5.5/23.3 画“谁选具体类型”的对照；关联常量也影响 dyn 兼容性。 |
| Edition 2018 / 2021；借用检查 | Edition 2018 [1.31](https://doc.rust-lang.org/1.100.1/releases.html#version-1310-2018-12-06)；Edition 2021 [1.56](https://doc.rust-lang.org/1.100.1/releases.html#version-1560-2021-10-21)；NLL [1.31](https://doc.rust-lang.org/1.100.1/releases.html#version-1310-2018-12-06)、[1.63 移除旧借用检查器](https://blog.rust-lang.org/2022/08/05/nll-by-default/) | A：1.1、第 14 章；B：用最后一次使用的反例解释 NLL 不改变析构时间，并区分 [Polonius 进展](https://blog.rust-lang.org/inside-rust/2023/10/06/polonius-update/) 与已稳定行为。 |
| 固定长度、按值遍历和创建数组 | const 泛型最低可用部分 [1.51](https://doc.rust-lang.org/1.100.1/releases.html#version-1510-2021-03-25)；数组 `IntoIterator` [1.53](https://doc.rust-lang.org/1.100.1/releases.html#version-1530-2021-06-17)、点号行为 Edition 2021 [1.56](https://doc.rust-lang.org/1.100.1/releases.html#version-1560-2021-10-21)；`array::from_fn` [1.63](https://doc.rust-lang.org/1.100.1/releases.html#version-1630-2022-08-11)、明确按索引递增 [1.88](https://doc.rust-lang.org/1.100.1/releases.html#version-1880-2025-06-26) | B：6.1 有数组、21 有泛型；C：在 6.1 加一组编号卡片，在 21.1 首次引入 `[T; N]` 的两个参数；不宣称通用泛型常量表达式已稳定。 |
| `cargo add`、工作区与 lints | `cargo add` [1.62](https://doc.rust-lang.org/1.100.1/releases.html#version-1620-2022-06-30)；workspace package / dependency 继承 [1.64](https://doc.rust-lang.org/1.100.1/releases.html#version-1640-2022-09-22)；`[lints]` 与 workspace lints [1.74](https://doc.rust-lang.org/1.100.1/releases.html#version-1740-2023-11-16) | A：32.1、32.2 已有依赖继承；B/C：加两成员共享版本、版次和 lint 的完整文件树，标明继承须在成员声明。 |
| 作用域线程 | `thread::scope` [1.63](https://doc.rust-lang.org/1.100.1/releases.html#version-1630-2022-08-11) | A：17.3、27.3、31.2；保留旧 `thread::scoped` 教训但先讲作用域返回前等候。 |
| 更短的模式处理 | let-else [1.65](https://doc.rust-lang.org/1.100.1/releases.html#version-1650-2022-11-03)；内层 or patterns [1.53](https://doc.rust-lang.org/1.100.1/releases.html#version-1530-2021-06-17)；let chains [1.88](https://doc.rust-lang.org/1.100.1/releases.html#version-1880-2025-06-26)、仅 Edition 2024 | A：7.2/7.3；补三种方法同一个拾取玩具的短例，展示失败分支离开当前流程和从左到右短路。 |
| 泛型关联类型 GAT | [1.65](https://doc.rust-lang.org/1.100.1/releases.html#version-1650-2022-11-03) | A：21.5 有借出例；B：加“借出卡在归还前有效”时间线，`where Self: 'a` 放进第二层。 |
| 延迟/一次初始化 | `OnceCell`/`OnceLock` [1.70](https://doc.rust-lang.org/1.100.1/releases.html#version-1700-2023-06-01)，`LazyCell`/`LazyLock` [1.80](https://doc.rust-lang.org/1.100.1/releases.html#version-1800-2024-07-25)，`OnceLock::wait` [1.86](https://doc.rust-lang.org/1.100.1/releases.html#version-1860-2025-04-03)，Lazy 的 `get` / `get_mut` / `force_mut` [1.94](https://doc.rust-lang.org/1.100.1/releases.html#version-1940-2026-03-05) | B：2.1 和 29.8 有 LazyLock，后者提到 OnceLock；C：15.4 加单线程两个选择，29.8 集中解释共享选型，不把 OnceLock 当自动执行初始化的类型。 |
| 检测终端、保留错误 | `std::io::IsTerminal` [1.70](https://doc.rust-lang.org/1.100.1/releases.html#version-1700-2023-06-01)；`Result::inspect_err` [1.76](https://doc.rust-lang.org/1.100.1/releases.html#version-1760-2024-02-08)；`core::error::Error` [1.81](https://doc.rust-lang.org/1.100.1/releases.html#version-1810-2024-09-05) | C：26.3 加终端/重定向同一命令，33.3 补记录错误而不消费；33.2 作 `no_std` 提示，能用 core trait 不等于有分配器或 std I/O。 |
| 异步三阶段 | `async fn`、块与 `.await` [1.39](https://doc.rust-lang.org/1.100.1/releases.html#version-1390-2019-11-07)；trait 的 `async fn` / RPITIT [1.75](https://doc.rust-lang.org/1.100.1/releases.html#version-1750-2023-12-28)；异步闭包、`AsyncFn*` 与 prelude [1.85](https://doc.rust-lang.org/1.100.1/releases.html#version-1850-2025-02-20) | A：25.5、23.3 已有 Future / RPITIT；B：notes 只有闭包一句，增 25.7，用捕获引用对比 `async \|\|` 和 `\|\| async`，解释公开 trait 的 Future `Send` 保证与 dyn 限制。运行时不是语言/标准库的一部分；不将 Tokio 的扩展写成 std。 |
| 安全边界和 C 字符串 | `extern "C-unwind"` [1.71](https://doc.rust-lang.org/1.100.1/releases.html#version-1710-2023-07-13)；`c"…"` / `offset_of!` [1.77](https://doc.rust-lang.org/1.100.1/releases.html#version-1770-2024-03-21)；`unsafe extern`、`#[unsafe(...)]` [1.82](https://doc.rust-lang.org/1.100.1/releases.html#version-1820-2024-10-17)、Edition 2024 的要求 [1.85](https://doc.rust-lang.org/1.100.1/releases.html#version-1850-2025-02-20)；定义 C variadic [1.99](https://doc.rust-lang.org/1.100.1/releases.html#version-1990-2026-10-01) | A：34.1–34.4 有 C 字符串、unsafe extern/属性；B/C：添加 `safe fn` vs 外块签名责任、ABI unwind/变参作为末尾进阶，且区分历史上早已能调用 C 变参与 1.99 能定义；用 [Reference ABI](https://doc.rust-lang.org/reference/items/external-blocks.html#abi)、[Edition Guide](https://doc.rust-lang.org/edition-guide/rust-2024/unsafe-extern.html) 校准。 |
| 诊断与配置检查 | `diagnostic::on_unimplemented` [1.78](https://doc.rust-lang.org/1.100.1/releases.html#version-1780-2024-05-02)、`do_not_recommend` [1.85](https://doc.rust-lang.org/1.100.1/releases.html#version-1850-2025-02-20)；`#[expect]` /`reason` [1.81](https://doc.rust-lang.org/1.100.1/releases.html#version-1810-2024-09-05)；rustc `--check-cfg` [1.79](https://doc.rust-lang.org/1.100.1/releases.html#version-1790-2024-06-13)、Cargo 默认检查 [1.80](https://doc.rust-lang.org/1.100.1/releases.html#version-1800-2024-07-25) | C：加 35.3，通过一个误拼的 cfg 看警告；诊断属性是提示不改变 trait 实现；用 [Reference diagnostics](https://doc.rust-lang.org/reference/attributes/diagnostics.html) 分清 `allow` 和“应出现”的 `expect`。 |
| 常量表达式 | inline `const { … }` [1.79](https://doc.rust-lang.org/1.100.1/releases.html#version-1790-2024-06-13)；`thread_local!` 的 `const {}` 初始化早在 1.59（[1.71](https://doc.rust-lang.org/1.100.1/releases.html#version-1710-2023-07-13) 补记） | C：4.4 区分函数能在常量上下文调用、要求本表达式编译期求值；29.9 如用 TLS 特殊语法，注明不等于任意全局可变变量。 |
| 安全的数组/切片/容器 API | `split_at_checked`、`Option::take_if` [1.80](https://doc.rust-lang.org/1.100.1/releases.html#version-1800-2024-07-25)；`is_none_or`、`repeat_n` [1.82](https://doc.rust-lang.org/1.100.1/releases.html#version-1820-2024-10-17)；切片与 HashMap `get_disjoint_mut`、`Vec::pop_if` [1.86](https://doc.rust-lang.org/1.100.1/releases.html#version-1860-2025-04-03)；`as_chunks` [1.88](https://doc.rust-lang.org/1.100.1/releases.html#version-1880-2025-06-26)；`Vec::from_fn`、字符串/切片 `trim_prefix` / `trim_suffix` [1.100](https://doc.rust-lang.org/1.100.1/releases.html#version-11000-2026-11-12) | B：19.4 已覆盖切片 disjoint；C：6.1、6.2、8.3、24.1–24.2 增小数组成对或修剪前缀；`as_chunks` 要展示不足一组的余数；字符串边界用 UTF-8 代码点而非“第几个字”，`str::split_at_checked` 的边界语义见 [API](https://doc.rust-lang.org/1.100.1/std/primitive.str.html#method.split_at_checked)。 |
| Box 切片遍历 | `IntoIterator for Box<[T]>` [1.80](https://doc.rust-lang.org/1.100.1/releases.html#version-1800-2024-07-25)；点号 `.into_iter()` 的迁移差异在 Edition 2024 [1.85](https://doc.rust-lang.org/1.100.1/releases.html#version-1850-2025-02-20) | C：11.4 链接 24.2 的借用/消费三格；[Edition Guide](https://doc.rust-lang.org/edition-guide/rust-2024/intoiterator-box-slice.html) 区分旧版方法调用兼容规则和 `IntoIterator::into_iter`；固定长度的 `Box<[T; N]>` 另在 [1.99](https://doc.rust-lang.org/1.100.1/releases.html#version-1990-2026-10-01) 获得实现，不与动态切片混称。 |
| 裸指针与裸引用 lint | `&raw const`、`&raw mut` [1.82](https://doc.rust-lang.org/1.100.1/releases.html#version-1820-2024-10-17)；[严格来源 API](https://blog.rust-lang.org/2025/01/09/Rust-1.84.0/) [1.84](https://doc.rust-lang.org/1.100.1/releases.html#version-1840-2025-01-09)；`raw_borrows_via_references` （默认 allow）与 `Layout::for_value_raw` [1.99](https://doc.rust-lang.org/1.100.1/releases.html#version-1990-2026-10-01) | A：19.1/19.2 示例已用 `&raw`；B/C：画“地址不等于读写许可”，补 `addr` / `with_addr` 的安全边界，链接 [ptr 文档](https://doc.rust-lang.org/1.100.1/std/ptr/index.html#provenance)，不教凭整数恢复有效指针；`Layout::for_value_raw` 放进阶，列出对动态布局的安全前提。 |
| 返回值精确捕获 | 一般 RPIT `use<…>` [1.82](https://doc.rust-lang.org/1.100.1/releases.html#version-1820-2024-10-17)；trait 返回位 [1.87](https://doc.rust-lang.org/1.100.1/releases.html#version-1870-2025-05-15)；2024 普通函数 RPIT 默认捕获域扩大 [1.85](https://doc.rust-lang.org/1.100.1/releases.html#version-1850-2025-02-20) | B：23.3、notes/基础知识已有一句，缺最短可通过/不可通过对照；[Edition Guide](https://doc.rust-lang.org/edition-guide/rust-2024/rpit-lifetime-capture.html) 与 [Reference](https://doc.rust-lang.org/reference/types/impl-trait.html) 核对哪些泛型必须列出，不和 outlives 约束混称。 |
| trait 对象上转型 | [1.86](https://doc.rust-lang.org/1.100.1/releases.html#version-1860-2025-04-03) | C：5.9 有 supertrait 但没有 trait object upcasting；23.1 用 `&dyn 子`→`&dyn 父` 对照，明确“擦除能力”不是任意下转型，26.4 链接 Any 用途。 |
| Edition 2024 行为迁移 | [1.85](https://doc.rust-lang.org/1.100.1/releases.html#version-1850-2025-02-20)：[RPIT](https://doc.rust-lang.org/edition-guide/rust-2024/rpit-lifetime-capture.html)、[if let 临时值](https://doc.rust-lang.org/edition-guide/rust-2024/temporary-if-let-scope.html)、[块尾临时值](https://doc.rust-lang.org/edition-guide/rust-2024/temporary-tail-expr-scope.html)、[Match ergonomics](https://doc.rust-lang.org/edition-guide/rust-2024/match-ergonomics.html)、[宏 expr](https://doc.rust-lang.org/edition-guide/rust-2024/macro-fragment-specifiers.html)、[`gen` 保留](https://doc.rust-lang.org/edition-guide/rust-2024/gen-keyword.html)、[static mut 引用](https://doc.rust-lang.org/edition-guide/rust-2024/static-mut-references.html)、[unsafe 操作](https://doc.rust-lang.org/edition-guide/rust-2024/unsafe-op-in-unsafe-fn.html) | B/C：notes/基础知识、29.8、25.1、34 有零散覆盖；1.6 为迁移导航，不复制各课细节；各课分别归属 7.2（显式模式）、9.2（定义宏的 Edition 决定 `expr` 片段行为）、11.6/12.1（析构时序）、19.1（函数签名与块职责）。 |
| Cargo 解析与 MSRV | `cargo add` MSRV-aware [1.79](https://doc.rust-lang.org/1.100.1/releases.html#version-1790-2024-06-13)；resolver fallback 可配置 [1.84](https://doc.rust-lang.org/1.100.1/releases.html#version-1840-2025-01-09)；resolver 3 随 Edition 2024 [1.85](https://doc.rust-lang.org/1.100.1/releases.html#version-1850-2025-02-20)；成员覆盖继承依赖的 `default-features` [1.99](https://doc.rust-lang.org/1.100.1/releases.html#version-1990-2026-10-01)（成员 Edition 2024+） | B：32.2 已有 resolver 3 虚拟工作区，缺 `rust-version`、fallback 不保证满足以及 Cargo 1.99 的行为；查 [Cargo resolver](https://doc.rust-lang.org/cargo/reference/resolver.html) / [workspace](https://doc.rust-lang.org/cargo/reference/workspaces.html)。 |
| 新版析构助手、分配器和 `!` | [1.100](https://doc.rust-lang.org/1.100.1/releases.html#version-11000-2026-11-12)：[官方详解](https://blog.rust-lang.org/2026/11/12/Rust-1.100.0/) | B：8.2 有 `!`，复核 1.100 fallback 改为 `!` 覆盖所有 Edition；C：11.6 加 `DropGuard` / `dismiss`（掉落时回调，不承诺 abort/forget 等）；B：20.1 已正确描述 `Box`/`Vec` 的部分 Allocator API 稳定，24.1 却仍说都需 Nightly，先统一并区分 GlobalAlloc、Allocator 与尚未稳定的容器入口。 |
| Cargo 自身 lint 与依赖最短发布年龄 | [1.100](https://doc.rust-lang.org/1.100.1/releases.html#version-11000-2026-11-12)：[官方详解](https://blog.rust-lang.org/2026/11/12/Rust-1.100.0/)、[Cargo 配置](https://doc.rust-lang.org/cargo/reference/config.html) | C：32.2 进阶补 `[lints.cargo]` 和 `cargo::unused_dependencies`、`.cargo/config.toml` 中 `[registry]` 的 [`global-min-publish-age`](https://doc.rust-lang.org/cargo/reference/config.html#registryglobal-min-publish-age)；它们不是安全审计，别承诺所有操作都适用。 |
| 明确不是稳定语言特性 | [Unstable Book](https://doc.rust-lang.org/1.100.1/unstable-book/) | A/B：5.7 trait alias、21.7 specialization、23.3 TAIT/关联类型 impl Trait、25.1 coroutine/gen blocks、28.3 自定义 auto trait/negative impl；入门主线只用稳定替代，Nightly 可选且标 gate。 |

## 逐篇盘点

基线共有 223 个纳入 Git 的 Markdown：`docs/` 219 个、仓库根与 `.github/prompts/` 4 个。下面按工作包归档；编号是本章唯一的文件名前缀，`index.md` 均指该行所在章目录。每行量化为一次独立审阅/验收；“补”从选题索引继承版本证据，未列出全站不相干特性不等于要求搬进此页。书目或流程页在“难点”栏给导航/组织建议，不硬加 Rust 例子。

### A 包：入门，第 1–8 章与站点导读

| 页 | 判定与最难段或空白 | 短例 / 配图 |
| --- | --- | --- |
| `docs/index.md` | A：五部分路线；第一次点哪篇仍需判断 | 入口标「先跑一句→改一句→借玩具」，并标清进阶部分可跳过 |
| `docs/前言.md` | B：内存安全、并发、实用性先于可见成果 | 把三项目标并成「少丢东西／一起做事／能运行」小图 |
| 1/index.md | B：「语法剪裁」导读抽象 | 按顺序列安装、运行、变量、判断四个可检查成果 |
| 1.0 | B：零成本抽象与错误驱动开发 | 故意拼错变量名，标出诊断箭头与修正结果 |
| 1.1 | B：渠道、Edition 与工具链区分已有，稳定版本号落后一档 | 示意 stable/beta/nightly 横轴 + `rustc --version` 与 Cargo 清单位于哪一层 |
| 1.2 | B：多平台安装同时引入命令行、编辑器和工具链 | 每平台给一个「命令→版本号」检查点，固定版本示例升级至 1.100.1 |
| 1.3 | A：最小 main | 先改一次输出；用三格标入口、宏、屏幕上的字 |
| 1.4 | B：把 crate 近似为项目，和 32 章冲突 | 用一个包内的 lib/bin 两个 crate 盒子，示例 `Option` 与需导入的 `Path` |
| 1.5 | B：格式控制一口气介绍太多 | 只用购物标签做 `{}`、`{:?}`、保留两位小数三个输出格 |
| 2/index.md | B：章首页只有标题 | 增「起名→选种类→把信息装成一组」导读 |
| 2.1 | B：遮蔽、推断和静态变量从同一节涌入；已有 LazyLock | 两张同名标签图先讲遮蔽；把全局初始化选型链接到 15.4/29.8 |
| 2.2 | B：位宽、标量值和溢出挤成大段 | 画 8 格、给 `checked_add` 的成功与越界输出；中英字符用同一例 |
| 2.3 | B：结构体关联函数展开过长、枚举入口迟 | 用「姓名／积分」具名展示；把元组、结构体、枚举对应到三个场景 |
| 3/index.md | B：语句、表达式略提即过 | 用一个打印语句和一个会得到分数的算式作目录按钮 |
| 3.1 | A：语句分类 | 给三行程序逐行贴「绑定」「做动作」标签，不把一切括号块说成语句 |
| 3.2 | B：块、赋值和分号混在一起 | `{ 2 + 3 }` 与 `{ 2 + 3; }` 两格：一个交出 5，一个交出 `()` |
| 3.3 | B：if 的值与三种循环需换脑筋 | 同一盒彩球用条件选颜色、用 for 数；用小图展示 loop 的 break 值 |
| 4/index.md | B：缺阅读路线 | 把参数和返回值在主线上，发散/常量/递归标进阶 |
| 4.1 | A：参数与返回表达式 | 给 `double(3)` 画进/出，改参数观察结果 |
| 4.2 | A：`!` 表示不正常返回 | 三岔小图对照返回值、提前退出、不会继续；连回 8.2 |
| 4.3 | B：C 入口和进程退出先于 Rust 示例 | 用 `main -> ExitCode` 的两个退出结果和参数采集一例，不把命令行参数写成 main 参数 |
| 4.4 | A：const fn 可在运行时用；C：inline const | 并排普通调用、数组长度中的调用与 `const { … }`，注明失败发生在哪一格 |
| 4.5 | B：斐波那契掩盖停止条件 | 先画三阶倒数和返回路线，再保留斐波那契为练习 |
| 5/index.md | B：定义抽象且长 | 先用「会发声」能力卡，给方法/derive/约束标学习顺序 |
| 5.1 | B：三种 self 参数靠文字 | 画查看／涂改／交走同一张卡并列对应 `&self`、`&mut self`、`self` |
| 5.2 | B：先出现 Box 与 Rc 的关联函数细节 | 从 `Card::new` 和 `card.name()` 对照有没有接收者 |
| 5.3 | B：扩展内建类型与孤儿规则易混 | 用本页本地 trait 添加 `double`，图示「trait 本地或满足类型本地的规则」 |
| 5.4 | A：完全限定语法 | 两个同名 `play` 的能力表：从点号歧义到 `<T as Trait>::play` |
| 5.5 | B：bound 四种写法易被当四个不同概念 | 保留同一个「能打印的玩具」函数，从短参数语法变到 where |
| 5.6 | A：derive 与手写实现 | 一张卡先加 `Debug` 再用 `{:?}` 看输出，标哪些 trait 要求字段也实现 |
| 5.7 | A：稳定替代与 Nightly 真别名已有区分 | 画超 trait + 一揽子实现，不把它当可直接代入的语法别名 |
| 5.8 | B：Sized 源码、比较 trait 和默认值同页 | `Display/Debug` 给双输出；读者表选「能排序／可能不可比」后再看 Sized |
| 5.9 | A：supertrait；C：缺到上转型的桥 | 从「会唱歌必会发声」引到 23.1，区别实现者约束和转换现有对象 |
| 5.10 | B：笼统孤儿规则与类型别名易混 | 米和秒各用 newtype，展示拒绝混用；进阶链接 Reference 的完整孤儿规则 |
| 5.11 | B：标题误写 5.9，重复且路线弱 | 改标题编号，列「实现能力／要求能力／动态选择」三个去向 |
| 5.12 | A：关联常量含默认值 | 不同动物卡有默认脚数、例外重写；验证使用 `Cat::LEGS` |
| 6/index.md | B：只有标题 | 导读用有格子的卡盒与一串文字，对照索引与切片 |
| 6.1 | B：DST 胖指针抢在切片体验后不久；C：安全分组与构造 API | 先 `array::from_fn` 生成编号，再画数组、借用范围、`as_chunks` 余数 |
| 6.2 | B：UTF-8 字节与字符不直观；C：安全切分与修剪 | 用 `"Hi你"` 字节格标合法边界，给 `split_at_checked` 和 `trim_prefix` 输出 |
| 7/index.md | B：只有标题 | 「拆包裹→选一个口味→同时满足条件」作导航 |
| 7.1 | B：先引入英文名再给操作 | 一行 `let (name, score) = …` 配拆盒图，和析构分开 |
| 7.2 | B：穷尽与 guards 已有，复杂借用模式需要 2024 边界 | 同一枚举画覆盖分支；用 `&Option<_>` 示范显式模式与绑定规则 |
| 7.3 | A：已有 let-else、let chains | 入口画默认离开与左到右失败短路；标意图再选写法 |
| 7.4 | A：参数位置可解构不可反驳模式 | 用点坐标 `(x, y)` 对比两次同样的结果，反例说明可失败模式需另处理 |
| 7.5 | B：总结难作为选择指南 | 给 `match`、`if let`、`let else`、`while let` 四格用途 |
| 8/index.md | B：严谨数学定位对新手有门槛 | 先用「一道菜有两样」与「饮料二选一」卡片再引到类型 |
| 8.1 | B：积类型、和类型的值计数 | 相同的两个口味与三个大小做组合格，枚举用二选一 |
| 8.2 | B：已有稳定 `!`，需讲 1.100 的推断默认值变化 | `()` 有一个返回结果、`!` 无结果；把 fallback 迁移独立成短反例 |
| 8.3 | B：niche 优化难，源码不是普适承诺；C：Option 新方法 | 小图把空指针留下的槽给 None；另用糖果盒示范 `take_if` 和 `is_none_or`。 |

### B 包：宏、泛型、闭包与派发，第 9、21–23 章

| 页 | 判定与最难段或空白 | 短例 / 配图 |
| --- | --- | --- |
| 9/index.md | B：「代码生成代码」仍抽象 | 先看 `vec![1, 2]` 的想象展开，再分声明式和过程宏 |
| 9.1 | B：历史、编译检查和自动生成挤在一起 | 对照函数收运行时值、宏先收语法；只演示一次 `dbg!` 与 `println!` 的区别 |
| 9.2 | A：声明式匹配、重复已有；C：Edition 2024 `expr` 片段差异 | 把 `hashmap!` 拆成「单对→多对→可尾逗号」，另给 `expr_2021` 两行规则 |
| 9.3 | B：过程宏要同时读两套 crate | 文件树并标箭头 `TokenStream → 检查语法 → 输出`；区分编译错误与 trait 诊断，后者链接 35.3 |
| 9.4 | B：三个库职责难分 | 从结构体名进、调用名出；在箭头上写 `proc-macro2`、`syn`、`quote` |
| 9.5 | B：宏调试与哲学内容并行 | 给一个展开前后、一个错误定位；标明 `cargo expand` 是独立工具 |
| 21/index.md | B：「抽象无性能损失」启发不够 | 为一只盒子更换标签，串成泛型→闭包→分派的导航 |
| 21.1 | B：容器多参数难懂；C：const 泛型最小入口 | 对照 `Crate<T>` 与 `[T; N]`，用两种盒子标元素类型与格子数 |
| 21.2 | A：函数泛型可独立推断 | 同一个函数收两种值；两色标出共享 T 与独立 A/B 的差别 |
| 21.3 | B：`impl<T>` 与类型的 `<T>` 相邻 | 用模板盒对照「所有 T」和「只有装 i32 的盒子」的方法 |
| 21.4 | B：约束语法易与 trait 定义混淆 | 给泛型函数加一道「东西必须会打印」入口门槛；从单 bound 到 where |
| 21.5 | A：已有 GAT；B：关联类型与借用期同讲 | 先画 `Iterator::Item` 固定在实现上，再画一次借出一次归还；最后解释 `Self: 'a` |
| 21.6 | B：`ConvertTo<T>` 多实现与关联类型只能选一次难比较 | 并排一张「能换多种币」和「每台机器只发一种票」卡 |
| 21.7 | A：明确实验性；B：交叉 impl 过早 | 主线改走明确的两个方法；Nightly 重叠关系画图并保留 gate |
| 22/index.md | B：匿名、lambda、捕获先出现 | 用 `let add = \\|x\\| x + bonus;` 标输入与外部变量 |
| 22.1 | B：捕获多个字段与借用方式难跟踪 | `name` 与 `points` 用不同颜色，展示 Edition 2021 起能精确捕获字段并链接指南 |
| 22.2 | B：把 move 误读成闭包只可调用一次 | 同一 move 闭包分别打印和取出 String；物品走向图标调用次数 |
| 22.3 | B：三种 Fn trait 的层级 | 用看、改、拿走三种动作并配 `Fn`→`FnMut`→`FnOnce` 约束表 |
| 22.4 | B：闭包匿名类型与 `fn` 指针混淆 | 展示不捕获时能转换、捕获后失败；用返回单一闭包与盒装两个形状对照 |
| 22.5 | B：标题有替换符，返回闭包和生命周期难 | 修复标题乱码，画返回闭包持有所有权或借用的轨迹 |
| 23/index.md | B：介绍编译期和运行期术语在先 | 先问「是现在知道谁唱，还是活动开始才知道」，再链接两路 |
| 23.1 | A：dyn/impl、虚表已有；C：上转型 | 两种动物放进盒子，然后把 `&dyn 子` 看作 `&dyn 父`；虚表画能力表，不承诺布局 |
| 23.2 | B：dyn 兼容表述需随 Reference 核对 async/RPITIT 与关联常量 | 用两份同一 trait 只改一个方法，表列 `Self: Sized` 方法为何可排除在动态调用外 |
| 23.3 | A：RPITIT/async fn in trait 有版本；B：`use<…>` 与 2024 捕获解释薄 | 以「谁选玩具／借条写了谁」两表讲 APIT/RPIT、普通函数与 trait，并串到 25.7 |

### C 包：内存与安全契约，第 10–20 章

| 页 | 判定与最难段或空白 | 短例 / 配图 |
| --- | --- | --- |
| 10/index.md | B：把 GC 与安全性对立过于笼统 | 画三条资源管理路线，强调 Rust 不是靠 GC 才能安全但允许泄漏 |
| 10.1 | B：地址、栈帧与堆容易被理解成 Rust 的全局保证 | 在概念图标「示意非布局保证」：函数格、Vec 句柄、缓冲区 |
| 10.2 | B：以系统的段错误解释内存错误，读者可能误认 UB 必崩 | 先用安全切片 `get` 处理越界；只比对结局，不运行坏指针 |
| 10.3 | B：多类内存错误缺对应机制 | “守门卡”表：越界、悬空、无效值分别由什么规则防止 |
| 11/index.md | B：只有标题 | 三格路线「谁持有→移交或复制→离开时清理」 |
| 11.1 | B：有 String 移动例，但把值都归为一个变量、把移动写成绑定作用域结束 | 画玩具移交，区分原绑定不可再读与值仍存在；补临时值与共享所有权的边界提示 |
| 11.2 | A：已有移动图；B：部分移动需要视觉分层 | 保留已有图，增加同一结构体两个字段只移走一个的短例 |
| 11.3 | A：Copy 值可继续使用 | 对比两张整数卡与只能交走的 String 盒子 |
| 11.4 | A：Box 所有权；C：装切片时按值迭代的 Edition 差异 | 画 Box 指向盒子的箭头，再链接 24.2 给出消费迭代示例 |
| 11.5 | B：Clone/Copy 规则多、成本容易误读 | 借 `String` 与 `Arc` 并列演示：clone 可能复制内容，也可能只多一份句柄 |
| 11.6 | B：drop flag 是模型，不是稳定布局；C：DropGuard / 块尾变化 | 用打印守卫画析构时序，再展示 1.100 守卫完成后 `dismiss`，注明不保证总运行 |
| 12/index.md | B：外链多于第一步 | “主人在哪→借到哪→返回借条”导航；外链放进阶 |
| 12.1 | B：作用域/析构时间/引用活跃期彼此混淆 | 用同一值画三轨，展示 2024 临时值变化，不说 NLL 使值提前 drop |
| 12.2 | A：共享与独占借用 | 一只玩具多人同时看／一人整理，两段交错短例 |
| 12.3 | B：规则背诵不如看到冲突 | 相同 `Vec` 交换最后一次读与 push，标拒绝的重叠片段 |
| 12.4 | B：`'static` 引用和 `T: 'static` 难分 | 用一张外借卡和自带玩具盒比较，强调标注不会延长实际寿命 |
| 12.5 | B：省略规则顺序不直观 | 表列一输入、多输入、含 `&self`；每格给一个编译器还原签名 |
| 13/index.md | B：效率和内存安全的概括大于实物 | 预告三个小事故：换标签、容器搬家、东西被收走 |
| 13.1 | A：含拒绝示例 | 只标一条主诊断和重叠箭头，再显示把读操作移前后的修复 |
| 13.2 | A：更改枚举使旧字段引用无效 | 双变体盒剖面图，展示更换变体前结束借用 |
| 13.3 | A：修改迭代中的 Vec | 画索引和借用范围，示范用第二个 Vec 收集后再追加 |
| 13.4 | A：安全 Rust 拒绝悬空借用 | 被清空的架子与滞留借条，改为按值返回并显示输出 |
| 13.5 | B：小结需连接失败模式 | 将三个案例压成「哪条引用失效／怎么修」三行表 |
| 14/index.md | A：NLL 基本冲突条件正确，B：标题可读性弱 | 在全称前写「借用常在最后一次使用后结束」，链接两处观察 |
| 14.1 | A：旧模型与 NLL 对照 | 时间线画读完再改，保留不能改后再读的镜像反例 |
| 14.2 | B：CFG、借用事实及求解难懂 | 画 if/else 两路汇合，颜色标实际仍用到引用的边；求解细节放进阶 |
| 14.3 | A：NLL 不是绕过别名约束；B：Polonius 需标现状和证据日期 | 用「新分析可能接受更多安全代码」对照稳定契约；版本状态查官方，不凭实验旗标承诺 |
| 15/index.md | B：先说 unsafe 再解释内部可变 | 两格「柜子借给大家看，值用规则更新」；按改值／检查借用导航 |
| 15.1 | A：Cell 的替换语义 | 票数计数器示范 `get`/`set`，另给非 Copy 值用 `replace` |
| 15.2 | A：已有借用保护图；B：运行期失败的替代不突出 | 把 guard 的花括号上色并加 `try_borrow_mut`，让失败是可见结果 |
| 15.3 | A：UnsafeCell 与铸类型不等价；B：安全证明抽象 | 在图旁标「只放松共享引用下可变限制，不放松独占或并发规则」 |
| 16/index.md | B：寻址与智能指针混合 | 画「箭头→东西」区分 `&` 和 `*` |
| 16.1 | A：Deref 适合表现指针式行为 | `Box<i32>` 与自定义包装各一行，写明并非任意类型的转换 |
| 16.2 | B：coercion、autoderef 两规则同页 | 两条路线：方法找不到沿箭头查、参数期望 `&str` 自动适配 |
| 16.3 | A：智能指针可复用底层接口 | `String` 调 `str` 方法标查找步骤，避免说一切方法都会转换 |
| 16.4 | A：某些地方编译器不自动帮忙 | `&*x` 和显式方法各画一格，说明 trait bound 推断不负责任意解引用 |
| 16.5 | B：Rc、Weak 与 Cow 解决不同问题 | 共享玩具的票数图与「只读就别复制，修改才拿副本」图分开 |
| 16.6 | B：术语回顾不足以判断写法 | 三问卡：需看底层？在传参数？在找方法？分别指向小节 |
| 17/index.md | B：C++／计数循环切入不够浅 | 用两台玩具车互相保管钥匙表示循环与 Weak |
| 17.1 | A：循环引用可泄漏 | 保留计数图，用 Weak 断开一条边并打印析构证明 |
| 17.2 | A：泄漏不等同内存不安全 | 列「占着柜子没归还」和「越过柜门乱拿」两种后果 |
| 17.3 | B：旧 scoped 故事、析构泄漏和修复原因容易混同 | 时间线标 `forget` 跳过清理、`thread::scope` 边界等完；不把 Drop 作为安全证明 |
| 18/index.md | B：只有标题 | 用「错误可处理→Result；程序假设破坏→panic」导入 |
| 18.1 | A：panic 的触发和定位 | 给 `get` 可恢复与索引越界小例，不把可恢复输入问题都写成 panic |
| 18.2 | B：abort、unwind、hook 容易当成同一件事 | 用两条流程；可选 `PanicHookInfo`（[1.81](https://doc.rust-lang.org/1.100.1/releases.html#version-1810-2024-09-05)）的位置与 `payload_as_str`（[1.91](https://doc.rust-lang.org/1.100.1/releases.html#version-1910-2025-10-30)），而非把 hook 写成异常处理 |
| 18.3 | B：panic safety 的半更新案例抽象 | 用两笔分数先验证再提交，画哪一步 panic 后仍保持不变式 |
| 18.4 | B：小结最好回到“谁能处理” | 三格判断题：传播、记录、终止，标 `catch_unwind` 不捕获 abort |
| 19/index.md | B：「消除了」需限定安全接口与契约 | 图画安全栅栏外的四种证明义务，不把 Miri 当无 UB 的证明 |
| 19.1 | B：标出哪些操作需 unsafe；C：2024 默认 lint 的语法责任对照 | 以签名的调用者契约和块的实现者义务画两层；注明默认警告可升级 |
| 19.2 | A：`&raw` 与地址计算有说明；C：严格来源小例 | 工具图「地址门牌／访问钥匙」，展示 `addr`/`with_addr` 而不读非法内存 |
| 19.3 | B：transmute 与读写前提太密 | 先用 `from_ne_bytes` 的安全替代；表拆布局、有效性、对齐、所有权 |
| 19.4 | A：已有 `get_disjoint_mut` | 把连续切分和离散两个位置图并排，失败格标重叠／越界 |
| 19.5 | B：协变和 PhantomData 数学文字重 | 用短借条加长借条对比 `&T` 与 `&mut T` 对 T；用图标承载关系 |
| 19.6 | B：UB 和“有时运行正常”混淆 | 区分明确 panic、指定条件、完全未定义，示例只用反例说明不执行 UB |
| 19.7 | B：需要可复用审核模板 | 四格：安全替代、调用前提、内部不变式、验证手段 |
| 20/index.md | A：已标 1.100.0 实现快照；B：缺初学者跳过路线 | 给 len/capacity/分配器图，标允许直接跳 24.1 |
| 20.1 | A：部分 Allocator API 稳定；B：RawVec 字段密 | 用 `new_in` 最短稳定例，标内部 RawVec 与公开入口 |
| 20.2 | B：扩容倍率容易被当契约 | 两次 push 时观察容量可能变化，标 `reserve` 保证不是倍数保证 |
| 20.3 | B：先看 drop 实现再遇 `may_dangle` | 箱中东西先收、箱体后收的双步图；不在稳定例启用内部属性 |
| 20.4 | B：安全边界的局部证明散落 | 表格列 `len ≤ capacity`、初始化、指针适用范围，旁边给安全 API |
| 20.5 | B：Vec 到切片与底层实现交叉 | 给 `&Vec<T> → &[T]` 路线，把 `as_slice` 源码折叠 |
| 20.6 | A：三类迭代与 drain 已有；B：内部 DropGuard 容易与公开类型混同 | 用四条所有权时间线对照借、改、取走、取走一个区间；单独注名同不同物 |
| 20.7 | B：先改 len 再清理尾元素不直观 | 画已有元素和尾区在 panic 前的归属；不要运行可能违反安全前提的旧代码 |

### D 包：集合、异步、标准库，第 24–26 章

| 页 | 判定与最难段或空白 | 短例 / 配图 |
| --- | --- | --- |
| 24/index.md | B：按类型罗列，不易选用 | 出一道找玩具的题，按顺序、按名字查找、去重分别指路 |
| 24.1 | B：说自定义分配器只可用 Nightly，与 20.1 矛盾；C：新版容器方法 | 修正 1.100 部分稳定；用 `Vec::from_fn` 编号、HashMap `get_disjoint_mut` 给两名玩家加分 |
| 24.2 | A：基本迭代器与 for 翻译；C：Box 切片 Edition 差异、`repeat_n` | 借／改／移走三格逐一标 Item 类型，配同一组商品先过滤再收集 |
| 25/index.md | B：文案可能把 Nightly 协程当稳定异步必学前置 | 设稳定主线 25.5→25.7；25.1–25.4/25.6 标理解模型或进阶 |
| 25.1 | A：区分 `yield`、`await` 与实验语法；B：历史名词多 | “一次交一个”“先等一等”两列，不把 `gen` 能当关键字视为可执行 |
| 25.2 | B：迭代器如何记住当前位置需具体化 | 用发卡机一拉出一张图，给 `next` 输出序列 |
| 25.3 | B：立即求值与惰性求值只看代码难发现 | 比较只取两张时打印次数，强调调用迭代器适配器不立即消费 |
| 25.4 | B：大状态机和 Nightly 运行方式有门槛 | 先画暂停→恢复→完成；稳定手写 enum 三次打印即可，Nightly 版留进阶 |
| 25.5 | A：Future / async-await 与现有图；B：Pin 与 executor/Waker 职责不清晰 | 用取餐编号图标谁通知、谁再 poll；只讲 Pin 保证，不把 pin 当锁 |
| 25.6 | A：没有公开的 Coroutine→Future 依赖；B：编译器模型表述多 | 两个接口各自输入/输出并排，明确不能把 Nightly trait 用在稳定公开签名 |
| 26/index.md | B：标准库路线太宽 | 按“换格式/读写/认类型”三项求助导航 |
| 26.1 | B：转换 trait 多且用途重合 | 表列借用视图、等价借用、消费转换、可能失败；同一 `String` 路线 |
| 26.2 | B：从复数开讲后不易看懂关联 Output | 两个分数卡或坐标组相加，箭头标 `Add::Output` 与左右参数 |
| 26.3 | A：平台字符串、文件路径、I/O；C：`IsTerminal` | 路线图把字节、路径、Unicode 解码标开；同一命令有/无重定向的两种输出 |
| 26.4 | A：Any 的 `'static` 范围和 downcast；B：运行时查不等于任意转换 | 用两只不透明盒 `downcast_ref` 成功/失败对照，链接 23.1 的上转型 |

### E 包：线程与消息，第 27–31 章

| 页 | 判定与最难段或空白 | 短例 / 配图 |
| --- | --- | --- |
| 27/index.md | A：防数据竞争不等于防死锁 | 再给一张“两人同时收玩具”路线图串到移动、共享、消息 |
| 27.1 | B：调度、并发、并行易混 | 一张桌子轮流与两张桌子同时操作对照，输出不依赖调度顺序 |
| 27.2 | A：原生线程与 join | 两条时间线标 `spawn`、工作、`join`；打印线程执行顺序不固定 |
| 27.3 | A：`thread::scope` 和 `spawn` 反例已有 | 用同一个局部计数对照是否能借用，并画作用域离开时的等待 |
| 27.4 | B：两个 trait 的区别还是抽象 | 同个玩具用“送走所有权”和“多人持读卡”演示，连接 28.1–28.2 |
| 28/index.md | B：知识抽象、重复上一章 | 开头问能不能交走、能不能共享访问；用一张双色表追踪 |
| 28.1 | A：Send 是安全移交的条件 | 比 `String` 与 `Rc<String>` 发送；不把 move 写成万能 |
| 28.2 | A：Sync 对应 `&T: Send` | 对照 `Mutex<T>` 与 `Cell<T>`，从同一箱借出的两张引用卡 |
| 28.3 | A：有 auto trait 和字段推导；B：自定义及手工 impl 容易误解 | 一格字段不合要求整辆车不能运；Nightly 负实现与 std 内建分开 |
| 28.4 | B：总结缺「查原因」步骤 | 诊断解题卡“哪个值／按值还是引用／哪个字段导致”，连到 async 的跨等待点 |
| 29/index.md | B：尚无一眼选工具的入口 | 先问想共享拥有、共享读、还是变更一个数字，再指向小节 |
| 29.1 | A：克隆增加计数、不复制值 | 用三个计数快照，强调 Arc 不把任意内部值变成 Sync |
| 29.2 | A：锁守卫与中毒；B：锁释放时间难见 | 锁→改→守卫掉落→解锁序列；用花括号控制持锁时间 |
| 29.3 | B：不同读写者和公平性容易误解 | 两名读者和一名写者时间图，不承诺谁先获取 |
| 29.4 | B：原子操作不等于所有组合都原子；排序概念进阶 | 用双时间线对比丢更新和 `fetch_add`，只在单纯计数例解释 Relaxed 范围 |
| 29.5 | B：哲学家例引入角色多 | 两人两把钥匙图，给一致锁顺序的修复示意，不实际卡死 |
| 29.6 | A：Barrier 等待 N 个参与者 | 三名队员集合并画合流，区分互斥和会合 |
| 29.7 | A：Condvar 和同一把 Mutex；B：醒来须重查条件 | 画「检查→释放锁等待→重新拿锁→再检查」，用 `wait_while` |
| 29.8 | A：`static mut` Edition 规则、LazyLock/OnceLock；B：初始化意图分层不够 | 上锁柜子与一次贴标签表，展示 `get_or_init`/按预置函数惰性初始化，引用 15.4 |
| 29.9 | A：线程局部各有副本；B：TLS 与共享全局同名易混 | 两个线程各打印自己的计数；可选解释 `thread_local!` 内的 `const {}` |
| 29.10 | A：单线程与多线程已有总结表；B：缺一次初始化／消息的入口 | 增问题驱动选型，保留运行期和编译期检查异同 |
| 30/index.md | A：消息所有权与共享变量对照 | 用邮筒图先讲有界/无界与阻塞，不先用「异步」泛称 |
| 30.1 | B：“异步管道”不等同 async runtime；`recv` 可阻塞 | 画无界队列与最后 sender 掉落后结束，别声称发送须同接收握手 |
| 30.2 | A：背压与有界容量；B：零容量更难 | 邮筒容量 1 与直接交手容量 0 两格，输出明确谁等谁 |
| 31/index.md | A：第三方为高层封装；B：选型需明确任务 | 按池、锁、通道、并行迭代分组，把 crate 版本与运行方式作为进阶 |
| 31.1 | B：任务、线程池生命周期、等结果不同概念 | 两工人三任务简图和 `join` 输出；验证依赖项目 |
| 31.2 | A：已有 std scope 首选、新旧对照 | 先用无依赖借变量的短例，旧库另列何时仍需线程池 |
| 31.3 | B：和 std 锁接口/中毒行为不同 | 一张简表列守卫、是否中毒与选型，不承诺普遍更快 |
| 31.4 | B：多个接收者/选择操作需要区别送给谁 | 画一条消息只给一个接收者的队列，再画两信箱选择，不写成广播 |
| 31.5 | B：分治切分与并行迭代同页多难点 | 两摞卡分开计算再合并，说明无序副作用不能靠输出顺序验证 |

### F 包：工程实践、备忘录、附录与项目说明

| 页 | 判定与最难段或空白 | 短例 / 配图 |
| --- | --- | --- |
| 32/index.md | A：包、crate、模块区分；B：依赖和可见性容易混同 | 画一个包含 bin/lib，每个含模块，分别画编译依赖箭头和模块查找 |
| 32.1 | B：仍固定 1.100.0；发布/yank 先于日常命令 | 先用 `new→run→check→test` 四格，发布命令放进阶且不用真实发布验例 |
| 32.2 | A：resolver 3 与依赖继承；C：MSRV、workspace lints、1.99/1.100 Cargo 更新 | 画两成员工作区，展示 `rust-version` 与 fallback，不把最短发布年龄当审计 |
| 32.3 | B：文件布局与路径/可见性三条规则 | 从 `mod` 装入、`use` 简称和 `pub` 开门画三格；用 `crate::` 与 `super::` 两条路线 |
| 33/index.md | A：按缺值与失败分 Option/Result | 用找图书和损坏图书卡比较，指向传播与组合 |
| 33.1 | B：以 C 空指针为对比需要前置；已有字节偏移解释 | 先用有没有书签，再用有原因的解析失败；各打印一次两种分支 |
| 33.2 | B：多重错误组合和泛型签名长；C：`core::error::Error` | 文件→文字→数字分三格，写出每种错误如何变成统一枚举；no_std 放提示 |
| 33.3 | A：将 `?` 用于 Option 和 Result；C：`inspect_err` | 画成功继续、失败转换并返还的箭头；加记录一次错误而不消费的例 |
| 33.4 | A：`main -> Result`；B：退出码和输出的关系不直观 | 显示成功退出与 Err 调试输出，指向 4.3 的 ExitCode |
| 33.5 | A：已说明 failure 终止维护；B：题名仍叫“新的” | 标明“历史：Failure 与替代”，用是否需可匹配错误表分手写、thiserror、anyhow |
| 34/index.md | B：ABI 定义抽象 | 画两人约定卡片顺序、尺寸和谁收回；分开“函数入口”和“数据布局” |
| 34.1 | B：ABI、unsafe 声明与调用方条件容易混 | 用一个整数函数的双语言签名对照；C-unwind 和 C 变参链接 34.5 |
| 34.2 | A：有 unsafe 属性和真实链接示例；B：指针先验较多 | 先画 C 字符串缓冲区、尾 NUL、可写区和调用者权限，再给命令 |
| 34.3 | A：有 `unsafe extern`；C：块内 `safe fn` 的判定 | 用统一参数限制的 C 小函数对照“签名责任”和“调用前提”，不把安全词当检查器 |
| 34.4 | A：repr(C) 例；B：对齐与生命周期并行引入 | 方格图标填充字节不等于业务字段，并列双方谁管理内存 |
| 35/index.md | B：只有标题 | “写给人读→让代码验证”两站，连 doctest 和诊断页 |
| 35.1 | A：rustdoc 与 docs.rs；B：围栏标注难 | “用法→可运行例→故意失败”三格，说明 `no_run` 仍会编译 |
| 35.2 | A：单元/集成测试；B：基准与稳定/Nightly 边界别混 | 画 `src` 与 `tests` 文件树，用同一个 gcd 从内部与公共接口各测一次 |
| `docs/codes/README.md` | B：只有“做些代码分析”和资源链接 | 说明是练习索引，补一个「先预测短代码输出，再运行」导读并链接 3.2 |
| `docs/notes/index.md` | A：AI 内容尚未逐条验证的醒目标识；B：后面的资源主题跳跃 | 分“已核验教程／资源待校对”，给初学者首选三条路径 |
| `docs/notes/AI领域.md` | B：历史资源链接，没有适合儿童的技术入口 | 标资源日期与外部来源性质，导航到工具/官方文档，不编造最新生态结论 |
| `docs/notes/Hello World 二进制文件巨大之谜.md` | B：大小参数/产物与平台混杂 | 同程序对照 debug/release 测量命令，注明结果依工具链目标而变 |
| `docs/notes/Rust Debug.md` | B：调试资源缺一条可跟随流程 | 给“读报错→打印一个值→断点”小流程，和 9.5 的宏展开分开 |
| `docs/notes/TODO.md` | B：草稿和链接容易被当已验证教材 | 标为待验证选题，去掉阅读路线的误导，按是否官方分类 |
| `docs/notes/[相关资料].md` | B：链接多、不好决定第一步 | 给 3 式导读「运行、找语法、查 API」各一个官方去处 |
| `docs/notes/awesome rust.md` | B：生态列表易随版本陈旧 | 配一张以需求分类的表，维护情况和 Rust 核心稳定 API 分开 |
| `docs/notes/marker trait.md` | A：把 auto trait 和普通标记区分；B：编译器“魔法”和已有边界 | 两张许可小票证明“无方法不等于自动实现”，链接 28.3，不启用自定义 auto trait |
| `docs/notes/关于类型的简短说明.md` | B：栈、堆、Sized 和所有权一次介绍 | 把可静态知道大小的盒和运行时知道长度的切片并列，区分值与引用 |
| `docs/notes/基础知识.md` | B：1.85 异步闭包、2024 捕获/临时值、let chains 已散列；缺复用路径 | 将现有版本短卡分别接 7.3、12.1、23.3、25.7 和 34.3，避免复制整份课程 |
| `docs/notes/字符串.md` | B：“都存只读数据段”不是语言布局保证 | `&'static str` 和 `String` 的访问/所有权图；安全切片例链 6.2 |
| `docs/notes/小抄.md` | B：Rustup 英文摘录和 “sss” 占位 | 改三行中文表：查看、更新、临时选工具链，链接第 1 章 |
| `docs/notes/开发工具.md` | B：库、内建子命令与外部程序同列 | 表列 `cargo check/add`、bacon、nextest 及是否需安装；不把 cargo-add 当必须外挂 |
| `docs/notes/指针.md` | B：创建、运算、读写的前提散落 | 同一盒地址画门牌、有效期、对齐和来源四格；链接 19.2 并避免执行 UB |
| `docs/notes/核心工具.md` | B：LLVM、GDB/LLDB 和 Miri 混作一类 | “编译→普通调试→特定未定义行为检查”表，Miri 标 Nightly 和验证限度 |
| `docs/notes/详解内存布局.md` | A：按目标举的 repr(C) 与填充图；B：动态大小/ABI 还难 | 保留现图，补一个 `size_of` / `offset_of!` 结果并注目标相关 |
| `docs/notes/详解所有权和借用.md` | A：有悬空/泄漏图；B：时间线与长文来回跳 | 一张图追踪玩具所有者、共享借用、归还；不增加已有重复图 |
| `docs/notes/错误处理的多种方式.md` | A：有流程图与依赖说明；B：组合器多且与 33 章重复 | 按“继续、给默认、向上报告”小表组织，`inspect_err` 链 33.3 |
| `docs/附录 词汇表.md` | B：已有 Feature Gate；C：现代术语索引不足 | Edition/MSRV/GAT/RPITIT/opaque/来源/C-unwind/async closure 逐项「一句话＋对应课」 |
| `README.md` | A：预览图、站点链接、本地启动均在；B：读者第一步可更显眼 | 给“只想学／想改站点”两个入口；不重复截图 |
| `RUST-EXAMPLES.md` | B：上一轮 1.100.0 快照、需按改稿后行号重新生成 | 在报告总览解释为何反例算预期失败；不手改自动生成的行号 |
| `RUST-REVIEW.md` | B：仍称 1.100.0 最新；历史发现不应冒充此次复核 | 分“上一轮证据／本轮新增／未验证”，保留确切构建警告与范围 |
| `.github/prompts/ruster.prompt.md` | B：已要求核对 AI 备忘录，但缺版本证据和儿童示例原则 | 加“官方版本链接→短例→图或不用图的理由”的复核清单；不动工作流 |

## 六个并行工作包（下一步实施）

每包从同一基线使用独立分支和 worktree。下列范围是唯一写入授权，跨包只加链接、提问题，不改别包的文件。新增页均在原目录内，不另建第六部分；现有数字排序可提供所列位置，lead 最后统一检查可见性并处理共享的 `.vitepress/config.mts`、`.vitepress/sidebar.ts` 与必要的共享脚本。图优先内嵌；需单独图资产时用各包独立文件名。

| 包与现有文件归属 | 功能主责 / 边界 | 新文件及侧边栏位置 |
| --- | --- | --- |
| A · 第 1–8 章目录及 `docs/index.md`、`docs/前言.md` | 工具链、Edition 与最小程序；2024 模式；const、数组、字符串、Option、`!` | `docs/第 1 章 步入Rust的世界（第一部分 基础知识）/1.6 Edition 2024 怎么读.md`，接 1.5，引用后续专题而不复述 |
| B · 第 9、21–23 章目录 | 宏片段 Edition、过程宏工程、const 泛型、GAT、闭包捕获、dyn 上转型、RPIT 精确捕获；异步闭包完整课程由 D 负责 | 不另起页；在 9.2、21.1、21.5、22.1、23.1–23.3 扩充 |
| C · 第 10–20 章目录 | 区分拥有／借用／析构、NLL、内部可变性、DropGuard、裸指针来源、Allocator 契约；公开集合用法交给 D | `docs/第 15 章 内部可变性/15.4 只初始化一次.md`，接 15.3；讲单线程 OnceCell/LazyCell，链接 E |
| D · 第 24–26 章目录 | 新集合/迭代 API、Box 切片迭代、Allocator 勘误、稳定 async、Pin、`AsyncFn*`、IsTerminal | `docs/第 25 章 协程/25.7 异步闭包.md`，接 25.6；25 章导读显著指向 25.5→25.7 |
| E · 第 27–31 章目录 | 作用域线程、Send/Sync、同步守卫、LazyLock/OnceLock、TLS、队列背压、第三方依赖实跑；与 C 在 29.8 对比 | 不另起页；在 27.3、29.8–29.10、30.1–30.2 扩充 |
| F · 第 32–35 章目录；`docs/notes/`、`docs/codes/` 全部 Markdown；`docs/附录 词汇表.md`、`README.md`、`RUST-EXAMPLES.md`、`RUST-REVIEW.md`、`.github/prompts/ruster.prompt.md` | Cargo/MSRV/工作区/新 lint、错误传播/诊断、C ABI、术语和备忘索引；根目录两份审查报告仅在各包合并且最终复验后更新 | `docs/第 34 章 FFI/34.5 ABI 进阶：展开和变参.md`，接 34.4；`docs/第 35 章 文档和测试/35.3 读懂警告.md`，接 35.2 |

各章节目录均指 `docs/第 N 章 …/` 内所有 Markdown（含 `index.md`）。跨包约定：B 负责 `impl Trait`/dyn 的定义，D 负责 async 闭包和 Future，E 负责何时要 Send；C 负责单线程初始化，E 负责跨线程初始化；A 负责 Edition 总导航，F 负责清单和迁移实操。由 lead 统一集成、复审，再一次推送和发布 Pages；本轮调研不提交、不推送、不发布。

### 集成验收（后续执行，不是本轮运行结果）

1. 各包按表复核每篇，记录短例的预期输出，优先保留准确的已有图。故意报错用 `rust,compile_fail,no_run` 并注明原因；外依赖用 `rust,cargo=依赖,no_run`，保留最小 Cargo 清单并单独实跑；Nightly 注明 feature gate 和稳定替代。
2. 合并后运行 `python3 scripts/audit-rust-examples.py --toolchain 1.100.1 --edition 2024`，确保没有未分类失败。脚本只编译，示例输出、Cargo 依赖示例和 FFI 另验证；如未验证 Nightly，明确列出。
3. `corepack pnpm docs:build`、`git diff --check`；检查产物的链接、图片与侧栏覆盖，再抽查 1.6、15.4、25.7、34.5/35.3 和此前出过问题的 11.2，验证移动端、Mermaid、搜索、Playground 与控制台 hydration。F 汇总本轮证据。

本次是静态内容缺口盘点，未重新编译全站示例、逐项验证第三方依赖和外链，也未执行页面验收。Rust 1.100.1 是线上最新稳定工具链；本机默认仍是 1.99.1，另装有 1.100.0，不能以旧版本代验。

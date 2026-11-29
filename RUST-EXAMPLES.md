# Rust 代码块编译清单

工具链：`rustc 1.100.1 (20ddd0171 2026-11-25)`；默认 Edition 2024。
扫描 224 篇 Markdown，提取 1278 个 Rust 代码块。
通过 1052 个、失败 0 个、预期失败 168 个、意外通过 0 个、Nightly 配置 15 个、Cargo 依赖 40 个、显式忽略 3 个。

先独立编译；没有 `fn main` 的片段先当库编译，失败后再尝试放进 `main`。仅检查编译，不链接、不运行、不安装依赖。
「失败」含有教学上刻意报错但未标注的例子、缺少上下文的片段、依赖其他 crate 的示例和真正需要更新的代码，不能直接视为缺陷。

## 第 1 章 步入Rust的世界（第一部分 基础知识）

| 文件与围栏行号 | 结果 | 首条诊断 |
| --- | --- | --- |
| [1.0 设计哲学.md:12](docs/%E7%AC%AC%201%20%E7%AB%A0%20%E6%AD%A5%E5%85%A5Rust%E7%9A%84%E4%B8%96%E7%95%8C%EF%BC%88%E7%AC%AC%E4%B8%80%E9%83%A8%E5%88%86%20%E5%9F%BA%E7%A1%80%E7%9F%A5%E8%AF%86%EF%BC%89/1.0%20%E8%AE%BE%E8%AE%A1%E5%93%B2%E5%AD%A6.md#L12) | 预期失败 | E0425 cannot find value `aples` in this scope |
| [1.0 设计哲学.md:66](docs/%E7%AC%AC%201%20%E7%AB%A0%20%E6%AD%A5%E5%85%A5Rust%E7%9A%84%E4%B8%96%E7%95%8C%EF%BC%88%E7%AC%AC%E4%B8%80%E9%83%A8%E5%88%86%20%E5%9F%BA%E7%A1%80%E7%9F%A5%E8%AF%86%EF%BC%89/1.0%20%E8%AE%BE%E8%AE%A1%E5%93%B2%E5%AD%A6.md#L66) | 预期失败 | E0277 cannot add `&str` to `{integer}` |
| [1.6 Edition 2024 怎么读.md:50](docs/%E7%AC%AC%201%20%E7%AB%A0%20%E6%AD%A5%E5%85%A5Rust%E7%9A%84%E4%B8%96%E7%95%8C%EF%BC%88%E7%AC%AC%E4%B8%80%E9%83%A8%E5%88%86%20%E5%9F%BA%E7%A1%80%E7%9F%A5%E8%AF%86%EF%BC%89/1.6%20Edition%202024%20%E6%80%8E%E4%B9%88%E8%AF%BB.md#L50) | 预期失败 | expected identifier, found reserved keyword `gen` |

## 第 2 章 变量和类型

| 文件与围栏行号 | 结果 | 首条诊断 |
| --- | --- | --- |
| [2.1 变量声明.md:51](docs/%E7%AC%AC%202%20%E7%AB%A0%20%E5%8F%98%E9%87%8F%E5%92%8C%E7%B1%BB%E5%9E%8B/2.1%20%E5%8F%98%E9%87%8F%E5%A3%B0%E6%98%8E.md#L51) | 预期失败 | E0384 cannot assign twice to immutable variable `x` |
| [2.1 变量声明.md:88](docs/%E7%AC%AC%202%20%E7%AB%A0%20%E5%8F%98%E9%87%8F%E5%92%8C%E7%B1%BB%E5%9E%8B/2.1%20%E5%8F%98%E9%87%8F%E5%A3%B0%E6%98%8E.md#L88) | 预期失败 | E0381 used binding `x` isn't initialized |
| [2.1 变量声明.md:126](docs/%E7%AC%AC%202%20%E7%AB%A0%20%E5%8F%98%E9%87%8F%E5%92%8C%E7%B1%BB%E5%9E%8B/2.1%20%E5%8F%98%E9%87%8F%E5%A3%B0%E6%98%8E.md#L126) | 预期失败 | in expressions, `_` can only be used on the left-hand side of an assignment |
| [2.1 变量声明.md:360](docs/%E7%AC%AC%202%20%E7%AB%A0%20%E5%8F%98%E9%87%8F%E5%92%8C%E7%B1%BB%E5%9E%8B/2.1%20%E5%8F%98%E9%87%8F%E5%A3%B0%E6%98%8E.md#L360) | 预期失败 | static_mut_refs creating a shared reference to mutable static |
| [2.1 变量声明.md:382](docs/%E7%AC%AC%202%20%E7%AB%A0%20%E5%8F%98%E9%87%8F%E5%92%8C%E7%B1%BB%E5%9E%8B/2.1%20%E5%8F%98%E9%87%8F%E5%A3%B0%E6%98%8E.md#L382) | 预期失败 | E0658 cannot call conditionally-const method `Vec::&lt;i32&gt;::push` in statics |
| [2.2 基本数据类型.md:337](docs/%E7%AC%AC%202%20%E7%AB%A0%20%E5%8F%98%E9%87%8F%E5%92%8C%E7%B1%BB%E5%9E%8B/2.2%20%E5%9F%BA%E6%9C%AC%E6%95%B0%E6%8D%AE%E7%B1%BB%E5%9E%8B.md#L337) | 预期失败 | E0308 mismatched types |
| [2.2 基本数据类型.md:674](docs/%E7%AC%AC%202%20%E7%AB%A0%20%E5%8F%98%E9%87%8F%E5%92%8C%E7%B1%BB%E5%9E%8B/2.2%20%E5%9F%BA%E6%9C%AC%E6%95%B0%E6%8D%AE%E7%B1%BB%E5%9E%8B.md#L674) | 预期失败 | E0308 mismatched types |
| [2.2 基本数据类型.md:699](docs/%E7%AC%AC%202%20%E7%AB%A0%20%E5%8F%98%E9%87%8F%E5%92%8C%E7%B1%BB%E5%9E%8B/2.2%20%E5%9F%BA%E6%9C%AC%E6%95%B0%E6%8D%AE%E7%B1%BB%E5%9E%8B.md#L699) | 预期失败 | E0606 casting `&str` as `u32` is invalid |
| [2.3 复合数据类型.md:294](docs/%E7%AC%AC%202%20%E7%AB%A0%20%E5%8F%98%E9%87%8F%E5%92%8C%E7%B1%BB%E5%9E%8B/2.3%20%E5%A4%8D%E5%90%88%E6%95%B0%E6%8D%AE%E7%B1%BB%E5%9E%8B.md#L294) | 预期失败 | E0308 mismatched types |
| [2.3 复合数据类型.md:415](docs/%E7%AC%AC%202%20%E7%AB%A0%20%E5%8F%98%E9%87%8F%E5%92%8C%E7%B1%BB%E5%9E%8B/2.3%20%E5%A4%8D%E5%90%88%E6%95%B0%E6%8D%AE%E7%B1%BB%E5%9E%8B.md#L415) | 预期失败 | E0370 enum discriminant overflowed |
| [2.3 复合数据类型.md:564](docs/%E7%AC%AC%202%20%E7%AB%A0%20%E5%8F%98%E9%87%8F%E5%92%8C%E7%B1%BB%E5%9E%8B/2.3%20%E5%A4%8D%E5%90%88%E6%95%B0%E6%8D%AE%E7%B1%BB%E5%9E%8B.md#L564) | 预期失败 | E0308 mismatched types |
| [2.3 复合数据类型.md:632](docs/%E7%AC%AC%202%20%E7%AB%A0%20%E5%8F%98%E9%87%8F%E5%92%8C%E7%B1%BB%E5%9E%8B/2.3%20%E5%A4%8D%E5%90%88%E6%95%B0%E6%8D%AE%E7%B1%BB%E5%9E%8B.md#L632) | 预期失败 | E0072 recursive type `Recursive` has infinite size |

## 第 3 章 语句和表达式

| 文件与围栏行号 | 结果 | 首条诊断 |
| --- | --- | --- |
| [3.2 表达式.md:66](docs/%E7%AC%AC%203%20%E7%AB%A0%20%E8%AF%AD%E5%8F%A5%E5%92%8C%E8%A1%A8%E8%BE%BE%E5%BC%8F/3.2%20%E8%A1%A8%E8%BE%BE%E5%BC%8F.md#L66) | 预期失败 | comparison operators cannot be chained |
| [3.3 if-else.md:108](docs/%E7%AC%AC%203%20%E7%AB%A0%20%E8%AF%AD%E5%8F%A5%E5%92%8C%E8%A1%A8%E8%BE%BE%E5%BC%8F/3.3%20if-else.md#L108) | 预期失败 | E0317 `if` may be missing an `else` clause |
| [3.3 if-else.md:318](docs/%E7%AC%AC%203%20%E7%AB%A0%20%E8%AF%AD%E5%8F%A5%E5%92%8C%E8%A1%A8%E8%BE%BE%E5%BC%8F/3.3%20if-else.md#L318) | 预期失败 | E0381 used binding `x` is possibly-uninitialized |

## 第 4 章 函数

| 文件与围栏行号 | 结果 | 首条诊断 |
| --- | --- | --- |
| [4.1 简介.md:73](docs/%E7%AC%AC%204%20%E7%AB%A0%20%E5%87%BD%E6%95%B0/4.1%20%E7%AE%80%E4%BB%8B.md#L73) | 预期失败 | E0308 mismatched types |
| [4.1 简介.md:117](docs/%E7%AC%AC%204%20%E7%AB%A0%20%E5%87%BD%E6%95%B0/4.1%20%E7%AE%80%E4%BB%8B.md#L117) | 预期失败 | E0308 mismatched types |
| [4.4 const fn.md:37](docs/%E7%AC%AC%204%20%E7%AB%A0%20%E5%87%BD%E6%95%B0/4.4%20const%20fn.md#L37) | 预期失败 | E0080 index out of bounds: the length is 3 but the index is 5 |
| [4.4 const fn.md:81](docs/%E7%AC%AC%204%20%E7%AB%A0%20%E5%87%BD%E6%95%B0/4.4%20const%20fn.md#L81) | 预期失败 | E0015 cannot call non-const method `&lt;T as Into&lt;i32&gt;&gt;::into` in constant functions |

## 第 5 章 trait

| 文件与围栏行号 | 结果 | 首条诊断 |
| --- | --- | --- |
| [5.10 newType pattern.md:24](docs/%E7%AC%AC%205%20%E7%AB%A0%20trait/5.10%20newType%20pattern.md#L24) | 预期失败 | E0308 arguments to this function are incorrect |
| [5.3 扩展方法.md:45](docs/%E7%AC%AC%205%20%E7%AB%A0%20trait/5.3%20%E6%89%A9%E5%B1%95%E6%96%B9%E6%B3%95.md#L45) | 预期失败 | E0117 only traits defined in the current crate can be implemented for types defined outside of the crate |
| [5.3 扩展方法.md:82](docs/%E7%AC%AC%205%20%E7%AB%A0%20trait/5.3%20%E6%89%A9%E5%B1%95%E6%96%B9%E6%B3%95.md#L82) | 预期失败 | E0782 expected a type, found a trait |
| [5.4 完整函数调用语法.md:35](docs/%E7%AC%AC%205%20%E7%AB%A0%20trait/5.4%20%E5%AE%8C%E6%95%B4%E5%87%BD%E6%95%B0%E8%B0%83%E7%94%A8%E8%AF%AD%E6%B3%95.md#L35) | 预期失败 | E0034 multiple applicable items in scope |
| [5.5 trait 约束和继承.md:145](docs/%E7%AC%AC%205%20%E7%AB%A0%20trait/5.5%20trait%20%E7%BA%A6%E6%9D%9F%E5%92%8C%E7%BB%A7%E6%89%BF.md#L145) | 预期失败 | E0277 the trait bound `T: Base` is not satisfied |
| [5.6 Derive.md:25](docs/%E7%AC%AC%205%20%E7%AB%A0%20trait/5.6%20Derive.md#L25) | 预期失败 | E0277 `Secret` doesn't implement `Debug` |
| [5.7 trait 别名.md:42](docs/%E7%AC%AC%205%20%E7%AB%A0%20trait/5.7%20trait%20%E5%88%AB%E5%90%8D.md#L42) | Nightly 配置 | 代码块指定 Nightly，未用稳定版编译 |
| [5.8 标准库中常见的 trait 简介.md:159](docs/%E7%AC%AC%205%20%E7%AB%A0%20trait/5.8%20%E6%A0%87%E5%87%86%E5%BA%93%E4%B8%AD%E5%B8%B8%E8%A7%81%E7%9A%84%20trait%20%E7%AE%80%E4%BB%8B.md#L159) | 预期失败 | E0277 the trait bound `f32: Ord` is not satisfied |
| [5.9 supertrait.md:88](docs/%E7%AC%AC%205%20%E7%AB%A0%20trait/5.9%20supertrait.md#L88) | 预期失败 | E0277 `Point` doesn't implement `std::fmt::Display` |

## 第 6 章 数组和字符串

| 文件与围栏行号 | 结果 | 首条诊断 |
| --- | --- | --- |
| [6.1 数组.md:38](docs/%E7%AC%AC%206%20%E7%AB%A0%20%E6%95%B0%E7%BB%84%E5%92%8C%E5%AD%97%E7%AC%A6%E4%B8%B2/6.1%20%E6%95%B0%E7%BB%84.md#L38) | 预期失败 | E0308 mismatched types |

## 第 7 章 模式解构

| 文件与围栏行号 | 结果 | 首条诊断 |
| --- | --- | --- |
| [7.2 match.md:73](docs/%E7%AC%AC%207%20%E7%AB%A0%20%E6%A8%A1%E5%BC%8F%E8%A7%A3%E6%9E%84/7.2%20match.md#L73) | 预期失败 | E0004 non-exhaustive patterns: `Direction::North` not covered |
| [7.2 match.md:181](docs/%E7%AC%AC%207%20%E7%AB%A0%20%E6%A8%A1%E5%BC%8F%E8%A7%A3%E6%9E%84/7.2%20match.md#L181) | 预期失败 | in expressions, `_` can only be used on the left-hand side of an assignment |
| [7.2 match.md:223](docs/%E7%AC%AC%207%20%E7%AB%A0%20%E6%A8%A1%E5%BC%8F%E8%A7%A3%E6%9E%84/7.2%20match.md#L223) | 预期失败 | E0308 mismatched types |
| [7.2 match.md:374](docs/%E7%AC%AC%207%20%E7%AB%A0%20%E6%A8%A1%E5%BC%8F%E8%A7%A3%E6%9E%84/7.2%20match.md#L374) | 预期失败 | E0004 non-exhaustive patterns: `i32::MIN..=i32::MAX` not covered |
| [7.2 match.md:531](docs/%E7%AC%AC%207%20%E7%AB%A0%20%E6%A8%A1%E5%BC%8F%E8%A7%A3%E6%9E%84/7.2%20match.md#L531) | 预期失败 | E0308 mismatched types |
| [7.2 match.md:590](docs/%E7%AC%AC%207%20%E7%AB%A0%20%E6%A8%A1%E5%BC%8F%E8%A7%A3%E6%9E%84/7.2%20match.md#L590) | 预期失败 | E0384 cannot assign twice to immutable variable `x` |
| [7.2 match.md:607](docs/%E7%AC%AC%207%20%E7%AB%A0%20%E6%A8%A1%E5%BC%8F%E8%A7%A3%E6%9E%84/7.2%20match.md#L607) | 预期失败 | E0308 mismatched types |
| [7.2 match.md:642](docs/%E7%AC%AC%207%20%E7%AB%A0%20%E6%A8%A1%E5%BC%8F%E8%A7%A3%E6%9E%84/7.2%20match.md#L642) | 预期失败 | E0596 cannot borrow `i` as mutable, as it is not declared as mutable |
| [7.2 match.md:714](docs/%E7%AC%AC%207%20%E7%AB%A0%20%E6%A8%A1%E5%BC%8F%E8%A7%A3%E6%9E%84/7.2%20match.md#L714) | 预期失败 | cannot explicitly borrow within an implicitly-borrowing pattern |
| [7.4 函数和闭包参数做模式解构.md:60](docs/%E7%AC%AC%207%20%E7%AB%A0%20%E6%A8%A1%E5%BC%8F%E8%A7%A3%E6%9E%84/7.4%20%E5%87%BD%E6%95%B0%E5%92%8C%E9%97%AD%E5%8C%85%E5%8F%82%E6%95%B0%E5%81%9A%E6%A8%A1%E5%BC%8F%E8%A7%A3%E6%9E%84.md#L60) | 预期失败 | E0005 refutable pattern in function argument |

## 第 8 章 深入类型系统

| 文件与围栏行号 | 结果 | 首条诊断 |
| --- | --- | --- |
| [8.2 Never Type.md:166](docs/%E7%AC%AC%208%20%E7%AB%A0%20%E6%B7%B1%E5%85%A5%E7%B1%BB%E5%9E%8B%E7%B3%BB%E7%BB%9F/8.2%20Never%20Type.md#L166) | 预期失败 | E0277 the trait bound `!: Default` is not satisfied |

## 第 9 章 宏

| 文件与围栏行号 | 结果 | 首条诊断 |
| --- | --- | --- |
| [9.1 简介 macro.md:57](docs/%E7%AC%AC%209%20%E7%AB%A0%20%E5%AE%8F/9.1%20%E7%AE%80%E4%BB%8B%20macro.md#L57) | 预期失败 | 2 positional arguments in format string, but no arguments were given |
| [9.2 声明式宏.md:166](docs/%E7%AC%AC%209%20%E7%AB%A0%20%E5%AE%8F/9.2%20%E5%A3%B0%E6%98%8E%E5%BC%8F%E5%AE%8F.md#L166) | 预期失败 | unexpected end of macro invocation |
| [9.2 声明式宏.md:525](docs/%E7%AC%AC%209%20%E7%AB%A0%20%E5%AE%8F/9.2%20%E5%A3%B0%E6%98%8E%E5%BC%8F%E5%AE%8F.md#L525) | 预期失败 | semicolon_in_expressions_from_macros trailing semicolon in macro used in expression position |
| [9.2 声明式宏.md:595](docs/%E7%AC%AC%209%20%E7%AB%A0%20%E5%AE%8F/9.2%20%E5%A3%B0%E6%98%8E%E5%BC%8F%E5%AE%8F.md#L595) | 预期失败 | E0425 cannot find value `score` in this scope |
| [9.3 过程宏.md:133](docs/%E7%AC%AC%209%20%E7%AB%A0%20%E5%AE%8F/9.3%20%E8%BF%87%E7%A8%8B%E5%AE%8F.md#L133) | Cargo 依赖 | 需要配套 Cargo 项目，未独立编译 |
| [9.3 过程宏.md:155](docs/%E7%AC%AC%209%20%E7%AB%A0%20%E5%AE%8F/9.3%20%E8%BF%87%E7%A8%8B%E5%AE%8F.md#L155) | Cargo 依赖 | 需要配套 Cargo 项目，未独立编译；依赖：macro-lib |
| [9.3 过程宏.md:188](docs/%E7%AC%AC%209%20%E7%AB%A0%20%E5%AE%8F/9.3%20%E8%BF%87%E7%A8%8B%E5%AE%8F.md#L188) | Cargo 依赖 | 需要配套 Cargo 项目，未独立编译 |
| [9.3 过程宏.md:202](docs/%E7%AC%AC%209%20%E7%AB%A0%20%E5%AE%8F/9.3%20%E8%BF%87%E7%A8%8B%E5%AE%8F.md#L202) | Cargo 依赖 | 需要配套 Cargo 项目，未独立编译；依赖：macro-lib |
| [9.3 过程宏.md:252](docs/%E7%AC%AC%209%20%E7%AB%A0%20%E5%AE%8F/9.3%20%E8%BF%87%E7%A8%8B%E5%AE%8F.md#L252) | Cargo 依赖 | 需要配套 Cargo 项目，未独立编译；依赖：quote、syn |
| [9.3 过程宏.md:282](docs/%E7%AC%AC%209%20%E7%AB%A0%20%E5%AE%8F/9.3%20%E8%BF%87%E7%A8%8B%E5%AE%8F.md#L282) | Cargo 依赖 | 需要配套 Cargo 项目，未独立编译；依赖：macro-lib |
| [9.3 过程宏.md:326](docs/%E7%AC%AC%209%20%E7%AB%A0%20%E5%AE%8F/9.3%20%E8%BF%87%E7%A8%8B%E5%AE%8F.md#L326) | Cargo 依赖 | 需要配套 Cargo 项目，未独立编译；依赖：quote、syn |
| [9.4 常用的宏开发库.md:48](docs/%E7%AC%AC%209%20%E7%AB%A0%20%E5%AE%8F/9.4%20%E5%B8%B8%E7%94%A8%E7%9A%84%E5%AE%8F%E5%BC%80%E5%8F%91%E5%BA%93.md#L48) | Cargo 依赖 | 需要配套 Cargo 项目，未独立编译；依赖：proc-macro2、quote |
| [9.4 常用的宏开发库.md:87](docs/%E7%AC%AC%209%20%E7%AB%A0%20%E5%AE%8F/9.4%20%E5%B8%B8%E7%94%A8%E7%9A%84%E5%AE%8F%E5%BC%80%E5%8F%91%E5%BA%93.md#L87) | Cargo 依赖 | 需要配套 Cargo 项目，未独立编译；依赖：macro-lib |
| [9.4 常用的宏开发库.md:103](docs/%E7%AC%AC%209%20%E7%AB%A0%20%E5%AE%8F/9.4%20%E5%B8%B8%E7%94%A8%E7%9A%84%E5%AE%8F%E5%BC%80%E5%8F%91%E5%BA%93.md#L103) | Cargo 依赖 | 需要配套 Cargo 项目，未独立编译；依赖：quote、syn |
| [9.4 常用的宏开发库.md:136](docs/%E7%AC%AC%209%20%E7%AB%A0%20%E5%AE%8F/9.4%20%E5%B8%B8%E7%94%A8%E7%9A%84%E5%AE%8F%E5%BC%80%E5%8F%91%E5%BA%93.md#L136) | Cargo 依赖 | 需要配套 Cargo 项目，未独立编译；依赖：macro-lib |
| [9.4 常用的宏开发库.md:155](docs/%E7%AC%AC%209%20%E7%AB%A0%20%E5%AE%8F/9.4%20%E5%B8%B8%E7%94%A8%E7%9A%84%E5%AE%8F%E5%BC%80%E5%8F%91%E5%BA%93.md#L155) | Cargo 依赖 | 需要配套 Cargo 项目，未独立编译；依赖：quote |
| [9.4 常用的宏开发库.md:175](docs/%E7%AC%AC%209%20%E7%AB%A0%20%E5%AE%8F/9.4%20%E5%B8%B8%E7%94%A8%E7%9A%84%E5%AE%8F%E5%BC%80%E5%8F%91%E5%BA%93.md#L175) | Cargo 依赖 | 需要配套 Cargo 项目，未独立编译；依赖：proc-macro2、quote |
| [9.5 宏的实践与哲学.md:117](docs/%E7%AC%AC%209%20%E7%AB%A0%20%E5%AE%8F/9.5%20%E5%AE%8F%E7%9A%84%E5%AE%9E%E8%B7%B5%E4%B8%8E%E5%93%B2%E5%AD%A6.md#L117) | 预期失败 | E0369 cannot multiply `&str` by `&str` |
| [9.5 宏的实践与哲学.md:135](docs/%E7%AC%AC%209%20%E7%AB%A0%20%E5%AE%8F/9.5%20%E5%AE%8F%E7%9A%84%E5%AE%9E%E8%B7%B5%E4%B8%8E%E5%93%B2%E5%AD%A6.md#L135) | Nightly 配置 | 代码块指定 Nightly，未用稳定版编译 |
| [9.5 宏的实践与哲学.md:376](docs/%E7%AC%AC%209%20%E7%AB%A0%20%E5%AE%8F/9.5%20%E5%AE%8F%E7%9A%84%E5%AE%9E%E8%B7%B5%E4%B8%8E%E5%93%B2%E5%AD%A6.md#L376) | Cargo 依赖 | 需要配套 Cargo 项目，未独立编译；依赖：serde、serde_json |

## 第 10 章 内存管理基础（第二部分 内存安全）

| 文件与围栏行号 | 结果 | 首条诊断 |
| --- | --- | --- |
| [10.3 内存安全.md:78](docs/%E7%AC%AC%2010%20%E7%AB%A0%20%E5%86%85%E5%AD%98%E7%AE%A1%E7%90%86%E5%9F%BA%E7%A1%80%EF%BC%88%E7%AC%AC%E4%BA%8C%E9%83%A8%E5%88%86%20%E5%86%85%E5%AD%98%E5%AE%89%E5%85%A8%EF%BC%89/10.3%20%E5%86%85%E5%AD%98%E5%AE%89%E5%85%A8.md#L78) | 预期失败 | E0381 used binding `x` isn't initialized |

## 第 11 章 所有权和移动语义

| 文件与围栏行号 | 结果 | 首条诊断 |
| --- | --- | --- |
| [11.1 什么是所有权.md:82](docs/%E7%AC%AC%2011%20%E7%AB%A0%20%E6%89%80%E6%9C%89%E6%9D%83%E5%92%8C%E7%A7%BB%E5%8A%A8%E8%AF%AD%E4%B9%89/11.1%20%E4%BB%80%E4%B9%88%E6%98%AF%E6%89%80%E6%9C%89%E6%9D%83.md#L82) | 预期失败 | E0382 borrow of moved value: `s` |
| [11.2 移动语义.md:92](docs/%E7%AC%AC%2011%20%E7%AB%A0%20%E6%89%80%E6%9C%89%E6%9D%83%E5%92%8C%E7%A7%BB%E5%8A%A8%E8%AF%AD%E4%B9%89/11.2%20%E7%A7%BB%E5%8A%A8%E8%AF%AD%E4%B9%89.md#L92) | 预期失败 | E0382 use of partially moved value: `case` |
| [11.3 复制语义.md:79](docs/%E7%AC%AC%2011%20%E7%AB%A0%20%E6%89%80%E6%9C%89%E6%9D%83%E5%92%8C%E7%A7%BB%E5%8A%A8%E8%AF%AD%E4%B9%89/11.3%20%E5%A4%8D%E5%88%B6%E8%AF%AD%E4%B9%89.md#L79) | 预期失败 | E0277 the trait bound `Foo: Clone` is not satisfied |
| [11.5 Clone VS Copy.md:47](docs/%E7%AC%AC%2011%20%E7%AB%A0%20%E6%89%80%E6%9C%89%E6%9D%83%E5%92%8C%E7%A7%BB%E5%8A%A8%E8%AF%AD%E4%B9%89/11.5%20Clone%20VS%20Copy.md#L47) | 预期失败 | E0382 borrow of moved value: `t1` |
| [11.6 析构函数.md:149](docs/%E7%AC%AC%2011%20%E7%AB%A0%20%E6%89%80%E6%9C%89%E6%9D%83%E5%92%8C%E7%A7%BB%E5%8A%A8%E8%AF%AD%E4%B9%89/11.6%20%E6%9E%90%E6%9E%84%E5%87%BD%E6%95%B0.md#L149) | 预期失败 | E0040 explicit use of destructor method |
| [11.6 析构函数.md:171](docs/%E7%AC%AC%2011%20%E7%AB%A0%20%E6%89%80%E6%9C%89%E6%9D%83%E5%92%8C%E7%A7%BB%E5%8A%A8%E8%AF%AD%E4%B9%89/11.6%20%E6%9E%90%E6%9E%84%E5%87%BD%E6%95%B0.md#L171) | 预期失败 | E0382 borrow of moved value: `v` |
| [11.6 析构函数.md:281](docs/%E7%AC%AC%2011%20%E7%AB%A0%20%E6%89%80%E6%9C%89%E6%9D%83%E5%92%8C%E7%A7%BB%E5%8A%A8%E8%AF%AD%E4%B9%89/11.6%20%E6%9E%90%E6%9E%84%E5%87%BD%E6%95%B0.md#L281) | 预期失败 | E0184 the trait `Copy` cannot be implemented for this type; the type has a destructor |

## 第 12 章 借用和生命周期

| 文件与围栏行号 | 结果 | 首条诊断 |
| --- | --- | --- |
| [12.2 借用.md:51](docs/%E7%AC%AC%2012%20%E7%AB%A0%20%E5%80%9F%E7%94%A8%E5%92%8C%E7%94%9F%E5%91%BD%E5%91%A8%E6%9C%9F/12.2%20%E5%80%9F%E7%94%A8.md#L51) | 预期失败 | E0502 cannot borrow `album` as mutable because it is also borrowed as immutable |
| [12.2 借用.md:86](docs/%E7%AC%AC%2012%20%E7%AB%A0%20%E5%80%9F%E7%94%A8%E5%92%8C%E7%94%9F%E5%91%BD%E5%91%A8%E6%9C%9F/12.2%20%E5%80%9F%E7%94%A8.md#L86) | 预期失败 | E0596 cannot borrow `*v` as mutable, as it is behind a `&` reference |
| [12.3 借用规则.md:30](docs/%E7%AC%AC%2012%20%E7%AB%A0%20%E5%80%9F%E7%94%A8%E5%92%8C%E7%94%9F%E5%91%BD%E5%91%A8%E6%9C%9F/12.3%20%E5%80%9F%E7%94%A8%E8%A7%84%E5%88%99.md#L30) | 预期失败 | E0502 cannot borrow `toys` as mutable because it is also borrowed as immutable |
| [12.3 借用规则.md:154](docs/%E7%AC%AC%2012%20%E7%AB%A0%20%E5%80%9F%E7%94%A8%E5%92%8C%E7%94%9F%E5%91%BD%E5%91%A8%E6%9C%9F/12.3%20%E5%80%9F%E7%94%A8%E8%A7%84%E5%88%99.md#L154) | 预期失败 | E0506 cannot assign to `x` because it is borrowed |
| [12.4 生命周期标记.md:81](docs/%E7%AC%AC%2012%20%E7%AB%A0%20%E5%80%9F%E7%94%A8%E5%92%8C%E7%94%9F%E5%91%BD%E5%91%A8%E6%9C%9F/12.4%20%E7%94%9F%E5%91%BD%E5%91%A8%E6%9C%9F%E6%A0%87%E8%AE%B0.md#L81) | 预期失败 | lifetime may not live long enough |
| [12.4 生命周期标记.md:225](docs/%E7%AC%AC%2012%20%E7%AB%A0%20%E5%80%9F%E7%94%A8%E5%92%8C%E7%94%9F%E5%91%BD%E5%91%A8%E6%9C%9F/12.4%20%E7%94%9F%E5%91%BD%E5%91%A8%E6%9C%9F%E6%A0%87%E8%AE%B0.md#L225) | 预期失败 | E0597 `n` does not live long enough |
| [12.5 省略生命周期标记.md:55](docs/%E7%AC%AC%2012%20%E7%AB%A0%20%E5%80%9F%E7%94%A8%E5%92%8C%E7%94%9F%E5%91%BD%E5%91%A8%E6%9C%9F/12.5%20%E7%9C%81%E7%95%A5%E7%94%9F%E5%91%BD%E5%91%A8%E6%9C%9F%E6%A0%87%E8%AE%B0.md#L55) | 预期失败 | E0597 `c` does not live long enough |
| [12.5 省略生命周期标记.md:113](docs/%E7%AC%AC%2012%20%E7%AB%A0%20%E5%80%9F%E7%94%A8%E5%92%8C%E7%94%9F%E5%91%BD%E5%91%A8%E6%9C%9F/12.5%20%E7%9C%81%E7%95%A5%E7%94%9F%E5%91%BD%E5%91%A8%E6%9C%9F%E6%A0%87%E8%AE%B0.md#L113) | 预期失败 | E0106 missing lifetime specifier |

## 第 13 章 借用检查

| 文件与围栏行号 | 结果 | 首条诊断 |
| --- | --- | --- |
| [13.1 编译错误示例.md:50](docs/%E7%AC%AC%2013%20%E7%AB%A0%20%E5%80%9F%E7%94%A8%E6%A3%80%E6%9F%A5/13.1%20%E7%BC%96%E8%AF%91%E9%94%99%E8%AF%AF%E7%A4%BA%E4%BE%8B.md#L50) | 预期失败 | E0506 cannot assign to `i` because it is borrowed |
| [13.1 编译错误示例.md:86](docs/%E7%AC%AC%2013%20%E7%AB%A0%20%E5%80%9F%E7%94%A8%E6%A3%80%E6%9F%A5/13.1%20%E7%BC%96%E8%AF%91%E9%94%99%E8%AF%AF%E7%A4%BA%E4%BE%8B.md#L86) | 预期失败 | E0503 cannot use `i` because it was mutably borrowed |
| [13.1 编译错误示例.md:106](docs/%E7%AC%AC%2013%20%E7%AB%A0%20%E5%80%9F%E7%94%A8%E6%A3%80%E6%9F%A5/13.1%20%E7%BC%96%E8%AF%91%E9%94%99%E8%AF%AF%E7%A4%BA%E4%BE%8B.md#L106) | 预期失败 | E0506 cannot assign to `i` because it is borrowed |
| [13.1 编译错误示例.md:128](docs/%E7%AC%AC%2013%20%E7%AB%A0%20%E5%80%9F%E7%94%A8%E6%A3%80%E6%9F%A5/13.1%20%E7%BC%96%E8%AF%91%E9%94%99%E8%AF%AF%E7%A4%BA%E4%BE%8B.md#L128) | 预期失败 | E0499 cannot borrow `i` as mutable more than once at a time |
| [13.1 编译错误示例.md:157](docs/%E7%AC%AC%2013%20%E7%AB%A0%20%E5%80%9F%E7%94%A8%E6%A3%80%E6%9F%A5/13.1%20%E7%BC%96%E8%AF%91%E9%94%99%E8%AF%AF%E7%A4%BA%E4%BE%8B.md#L157) | 预期失败 | E0502 cannot borrow `s` as mutable because it is also borrowed as immutable |
| [13.2 内存不安全示例：修改枚举.md:37](docs/%E7%AC%AC%2013%20%E7%AB%A0%20%E5%80%9F%E7%94%A8%E6%A3%80%E6%9F%A5/13.2%20%E5%86%85%E5%AD%98%E4%B8%8D%E5%AE%89%E5%85%A8%E7%A4%BA%E4%BE%8B%EF%BC%9A%E4%BF%AE%E6%94%B9%E6%9E%9A%E4%B8%BE.md#L37) | 预期失败 | E0506 cannot assign to `x` because it is borrowed |
| [13.3 内存不安全示例：迭代器失效.md:74](docs/%E7%AC%AC%2013%20%E7%AB%A0%20%E5%80%9F%E7%94%A8%E6%A3%80%E6%9F%A5/13.3%20%E5%86%85%E5%AD%98%E4%B8%8D%E5%AE%89%E5%85%A8%E7%A4%BA%E4%BE%8B%EF%BC%9A%E8%BF%AD%E4%BB%A3%E5%99%A8%E5%A4%B1%E6%95%88.md#L74) | 预期失败 | E0502 cannot borrow `arr` as mutable because it is also borrowed as immutable |
| [13.4 内存不安全示例：悬空指针.md:32](docs/%E7%AC%AC%2013%20%E7%AB%A0%20%E5%80%9F%E7%94%A8%E6%A3%80%E6%9F%A5/13.4%20%E5%86%85%E5%AD%98%E4%B8%8D%E5%AE%89%E5%85%A8%E7%A4%BA%E4%BE%8B%EF%BC%9A%E6%82%AC%E7%A9%BA%E6%8C%87%E9%92%88.md#L32) | 预期失败 | E0515 cannot return reference to local variable `s` |

## 第 14 章 NLL

| 文件与围栏行号 | 结果 | 首条诊断 |
| --- | --- | --- |
| [14.1 NLL 要解决的问题.md:151](docs/%E7%AC%AC%2014%20%E7%AB%A0%20NLL/14.1%20NLL%20%E8%A6%81%E8%A7%A3%E5%86%B3%E7%9A%84%E9%97%AE%E9%A2%98.md#L151) | 预期失败 | E0502 cannot borrow `text` as mutable because it is also borrowed as immutable |
| [14.2 NLL 的原理.md:20](docs/%E7%AC%AC%2014%20%E7%AB%A0%20NLL/14.2%20NLL%20%E7%9A%84%E5%8E%9F%E7%90%86.md#L20) | 预期失败 | E0499 cannot borrow `data` as mutable more than once at a time |
| [14.3 小结.md:33](docs/%E7%AC%AC%2014%20%E7%AB%A0%20NLL/14.3%20%E5%B0%8F%E7%BB%93.md#L33) | 预期失败 | E0499 cannot borrow `*map` as mutable more than once at a time |

## 第 15 章 内部可变性

| 文件与围栏行号 | 结果 | 首条诊断 |
| --- | --- | --- |
| [15.2 RefCell.md:201](docs/%E7%AC%AC%2015%20%E7%AB%A0%20%E5%86%85%E9%83%A8%E5%8F%AF%E5%8F%98%E6%80%A7/15.2%20RefCell.md#L201) | 预期失败 | E0277 `RefCell&lt;Vec&lt;i32&gt;&gt;` cannot be shared between threads safely |
| [15.3 UnsafeCell.md:41](docs/%E7%AC%AC%2015%20%E7%AB%A0%20%E5%86%85%E9%83%A8%E5%8F%AF%E5%8F%98%E6%80%A7/15.3%20UnsafeCell.md#L41) | 预期失败 | E0594 cannot assign to `self.value`, which is behind a `&` reference |
| [15.3 UnsafeCell.md:68](docs/%E7%AC%AC%2015%20%E7%AB%A0%20%E5%86%85%E9%83%A8%E5%8F%AF%E5%8F%98%E6%80%A7/15.3%20UnsafeCell.md#L68) | 预期失败 | invalid_reference_casting assigning to `&T` is undefined behavior, consider using an `UnsafeCell` |
| [15.3 UnsafeCell.md:99](docs/%E7%AC%AC%2015%20%E7%AB%A0%20%E5%86%85%E9%83%A8%E5%8F%AF%E5%8F%98%E6%80%A7/15.3%20UnsafeCell.md#L99) | 预期失败 | lifetime may not live long enough |
| [15.4 只初始化一次.md:234](docs/%E7%AC%AC%2015%20%E7%AB%A0%20%E5%86%85%E9%83%A8%E5%8F%AF%E5%8F%98%E6%80%A7/15.4%20%E5%8F%AA%E5%88%9D%E5%A7%8B%E5%8C%96%E4%B8%80%E6%AC%A1.md#L234) | 预期失败 | E0277 `OnceCell&lt;String&gt;` cannot be shared between threads safely |

## 第 16 章 解引用

| 文件与围栏行号 | 结果 | 首条诊断 |
| --- | --- | --- |
| [16.3 自动解引用的用处.md:112](docs/%E7%AC%AC%2016%20%E7%AB%A0%20%E8%A7%A3%E5%BC%95%E7%94%A8/16.3%20%E8%87%AA%E5%8A%A8%E8%A7%A3%E5%BC%95%E7%94%A8%E7%9A%84%E7%94%A8%E5%A4%84.md#L112) | 预期失败 | E0382 borrow of moved value: `s` |
| [16.4 有时候需要手动处理.md:59](docs/%E7%AC%AC%2016%20%E7%AB%A0%20%E8%A7%A3%E5%BC%95%E7%94%A8/16.4%20%E6%9C%89%E6%97%B6%E5%80%99%E9%9C%80%E8%A6%81%E6%89%8B%E5%8A%A8%E5%A4%84%E7%90%86.md#L59) | 预期失败 | E0308 mismatched types |

## 第 17 章 泄漏

| 文件与围栏行号 | 结果 | 首条诊断 |
| --- | --- | --- |
| [17.1 内存泄漏.md:83](docs/%E7%AC%AC%2017%20%E7%AB%A0%20%E6%B3%84%E6%BC%8F/17.1%20%E5%86%85%E5%AD%98%E6%B3%84%E6%BC%8F.md#L83) | 预期失败 | E0382 assign to part of moved value: `*node2` |
| [17.1 内存泄漏.md:101](docs/%E7%AC%AC%2017%20%E7%AB%A0%20%E6%B3%84%E6%BC%8F/17.1%20%E5%86%85%E5%AD%98%E6%B3%84%E6%BC%8F.md#L101) | 预期失败 | E0382 use of partially moved value: `node1` |
| [17.1 内存泄漏.md:125](docs/%E7%AC%AC%2017%20%E7%AB%A0%20%E6%B3%84%E6%BC%8F/17.1%20%E5%86%85%E5%AD%98%E6%B3%84%E6%BC%8F.md#L125) | 预期失败 | E0382 assign of moved value: `node2` |
| [17.1 内存泄漏.md:153](docs/%E7%AC%AC%2017%20%E7%AB%A0%20%E6%B3%84%E6%BC%8F/17.1%20%E5%86%85%E5%AD%98%E6%B3%84%E6%BC%8F.md#L153) | 预期失败 | E0594 cannot assign to data in an `Rc` |

## 第 18 章 Panic

| 文件与围栏行号 | 结果 | 首条诊断 |
| --- | --- | --- |
| [18.3 Panic Safety.md:149](docs/%E7%AC%AC%2018%20%E7%AB%A0%20Panic/18.3%20Panic%20Safety.md#L149) | 预期失败 | E0277 the type `&mut Vec&lt;i32&gt;` may not be safely transferred across an unwind boundary |

## 第 19 章 Unsafe

| 文件与围栏行号 | 结果 | 首条诊断 |
| --- | --- | --- |
| [19.3 内置函数.md:125](docs/%E7%AC%AC%2019%20%E7%AB%A0%20Unsafe/19.3%20%E5%86%85%E7%BD%AE%E5%87%BD%E6%95%B0.md#L125) | 预期失败 | E0507 cannot move out of `*x` which is behind a mutable reference |
| [19.4 分割借用.md:76](docs/%E7%AC%AC%2019%20%E7%AB%A0%20Unsafe/19.4%20%E5%88%86%E5%89%B2%E5%80%9F%E7%94%A8.md#L76) | 预期失败 | E0499 cannot borrow `x[_]` as mutable more than once at a time |
| [19.5 协变.md:117](docs/%E7%AC%AC%2019%20%E7%AB%A0%20Unsafe/19.5%20%E5%8D%8F%E5%8F%98.md#L117) | 预期失败 | lifetime may not live long enough |
| [19.5 协变.md:145](docs/%E7%AC%AC%2019%20%E7%AB%A0%20Unsafe/19.5%20%E5%8D%8F%E5%8F%98.md#L145) | 预期失败 | lifetime may not live long enough |
| [19.5 协变.md:171](docs/%E7%AC%AC%2019%20%E7%AB%A0%20Unsafe/19.5%20%E5%8D%8F%E5%8F%98.md#L171) | 预期失败 | lifetime may not live long enough |
| [19.5 协变.md:185](docs/%E7%AC%AC%2019%20%E7%AB%A0%20Unsafe/19.5%20%E5%8D%8F%E5%8F%98.md#L185) | 预期失败 | lifetime may not live long enough |
| [19.5 协变.md:201](docs/%E7%AC%AC%2019%20%E7%AB%A0%20Unsafe/19.5%20%E5%8D%8F%E5%8F%98.md#L201) | 预期失败 | E0392 lifetime parameter `'a` is never used |
| [19.5 协变.md:266](docs/%E7%AC%AC%2019%20%E7%AB%A0%20Unsafe/19.5%20%E5%8D%8F%E5%8F%98.md#L266) | 预期失败 | E0597 `local` does not live long enough |

## 第 20 章 Vec 源码分析

| 文件与围栏行号 | 结果 | 首条诊断 |
| --- | --- | --- |
| [20.2 内存扩容.md:163](docs/%E7%AC%AC%2020%20%E7%AB%A0%20Vec%20%E6%BA%90%E7%A0%81%E5%88%86%E6%9E%90/20.2%20%E5%86%85%E5%AD%98%E6%89%A9%E5%AE%B9.md#L163) | 预期失败 | E0502 cannot borrow `values` as mutable because it is also borrowed as immutable |
| [20.3 内存释放.md:168](docs/%E7%AC%AC%2020%20%E7%AB%A0%20Vec%20%E6%BA%90%E7%A0%81%E5%88%86%E6%9E%90/20.3%20%E5%86%85%E5%AD%98%E9%87%8A%E6%94%BE.md#L168) | 预期失败 | E0597 `data` does not live long enough |
| [20.3 内存释放.md:214](docs/%E7%AC%AC%2020%20%E7%AB%A0%20Vec%20%E6%BA%90%E7%A0%81%E5%88%86%E6%9E%90/20.3%20%E5%86%85%E5%AD%98%E9%87%8A%E6%94%BE.md#L214) | Nightly 配置 | 代码块指定 Nightly，未用稳定版编译 |

## 第 21 章 泛型（第三部分 高级抽象）

| 文件与围栏行号 | 结果 | 首条诊断 |
| --- | --- | --- |
| [21.1 数据结构中的泛型.md:92](docs/%E7%AC%AC%2021%20%E7%AB%A0%20%E6%B3%9B%E5%9E%8B%EF%BC%88%E7%AC%AC%E4%B8%89%E9%83%A8%E5%88%86%20%E9%AB%98%E7%BA%A7%E6%8A%BD%E8%B1%A1%EF%BC%89/21.1%20%E6%95%B0%E6%8D%AE%E7%BB%93%E6%9E%84%E4%B8%AD%E7%9A%84%E6%B3%9B%E5%9E%8B.md#L92) | 预期失败 | E0392 type parameter `T` is never used |
| [21.1 数据结构中的泛型.md:169](docs/%E7%AC%AC%2021%20%E7%AB%A0%20%E6%B3%9B%E5%9E%8B%EF%BC%88%E7%AC%AC%E4%B8%89%E9%83%A8%E5%88%86%20%E9%AB%98%E7%BA%A7%E6%8A%BD%E8%B1%A1%EF%BC%89/21.1%20%E6%95%B0%E6%8D%AE%E7%BB%93%E6%9E%84%E4%B8%AD%E7%9A%84%E6%B3%9B%E5%9E%8B.md#L169) | 预期失败 | E0308 mismatched types |
| [21.2 函数中的泛型.md:44](docs/%E7%AC%AC%2021%20%E7%AB%A0%20%E6%B3%9B%E5%9E%8B%EF%BC%88%E7%AC%AC%E4%B8%89%E9%83%A8%E5%88%86%20%E9%AB%98%E7%BA%A7%E6%8A%BD%E8%B1%A1%EF%BC%89/21.2%20%E5%87%BD%E6%95%B0%E4%B8%AD%E7%9A%84%E6%B3%9B%E5%9E%8B.md#L44) | 预期失败 | E0308 mismatched types |
| [21.3 impl 块中的泛型.md:50](docs/%E7%AC%AC%2021%20%E7%AB%A0%20%E6%B3%9B%E5%9E%8B%EF%BC%88%E7%AC%AC%E4%B8%89%E9%83%A8%E5%88%86%20%E9%AB%98%E7%BA%A7%E6%8A%BD%E8%B1%A1%EF%BC%89/21.3%20impl%20%E5%9D%97%E4%B8%AD%E7%9A%84%E6%B3%9B%E5%9E%8B.md#L50) | 预期失败 | E0425 cannot find type `T` in this scope |
| [21.4 泛型参数约束.md:76](docs/%E7%AC%AC%2021%20%E7%AB%A0%20%E6%B3%9B%E5%9E%8B%EF%BC%88%E7%AC%AC%E4%B8%89%E9%83%A8%E5%88%86%20%E9%AB%98%E7%BA%A7%E6%8A%BD%E8%B1%A1%EF%BC%89/21.4%20%E6%B3%9B%E5%9E%8B%E5%8F%82%E6%95%B0%E7%BA%A6%E6%9D%9F.md#L76) | 预期失败 | E0369 binary operation `&lt;` cannot be applied to type `T` |
| [21.4 泛型参数约束.md:193](docs/%E7%AC%AC%2021%20%E7%AB%A0%20%E6%B3%9B%E5%9E%8B%EF%BC%88%E7%AC%AC%E4%B8%89%E9%83%A8%E5%88%86%20%E9%AB%98%E7%BA%A7%E6%8A%BD%E8%B1%A1%EF%BC%89/21.4%20%E6%B3%9B%E5%9E%8B%E5%8F%82%E6%95%B0%E7%BA%A6%E6%9D%9F.md#L193) | 预期失败 | E0277 can't compare `T` with `T` |
| [21.6 何时使用关联类型.md:25](docs/%E7%AC%AC%2021%20%E7%AB%A0%20%E6%B3%9B%E5%9E%8B%EF%BC%88%E7%AC%AC%E4%B8%89%E9%83%A8%E5%88%86%20%E9%AB%98%E7%BA%A7%E6%8A%BD%E8%B1%A1%EF%BC%89/21.6%20%E4%BD%95%E6%97%B6%E4%BD%BF%E7%94%A8%E5%85%B3%E8%81%94%E7%B1%BB%E5%9E%8B.md#L25) | 预期失败 | E0119 conflicting implementations of trait `ConvertTo` for type `i32` |
| [21.6 何时使用关联类型.md:56](docs/%E7%AC%AC%2021%20%E7%AB%A0%20%E6%B3%9B%E5%9E%8B%EF%BC%88%E7%AC%AC%E4%B8%89%E9%83%A8%E5%88%86%20%E9%AB%98%E7%BA%A7%E6%8A%BD%E8%B1%A1%EF%BC%89/21.6%20%E4%BD%95%E6%97%B6%E4%BD%BF%E7%94%A8%E5%85%B3%E8%81%94%E7%B1%BB%E5%9E%8B.md#L56) | 预期失败 | E0283 type annotations needed |
| [21.7 泛型特化.md:63](docs/%E7%AC%AC%2021%20%E7%AB%A0%20%E6%B3%9B%E5%9E%8B%EF%BC%88%E7%AC%AC%E4%B8%89%E9%83%A8%E5%88%86%20%E9%AB%98%E7%BA%A7%E6%8A%BD%E8%B1%A1%EF%BC%89/21.7%20%E6%B3%9B%E5%9E%8B%E7%89%B9%E5%8C%96.md#L63) | Nightly 配置 | 代码块指定 Nightly，未用稳定版编译 |
| [21.7 泛型特化.md:307](docs/%E7%AC%AC%2021%20%E7%AB%A0%20%E6%B3%9B%E5%9E%8B%EF%BC%88%E7%AC%AC%E4%B8%89%E9%83%A8%E5%88%86%20%E9%AB%98%E7%BA%A7%E6%8A%BD%E8%B1%A1%EF%BC%89/21.7%20%E6%B3%9B%E5%9E%8B%E7%89%B9%E5%8C%96.md#L307) | 预期失败 | E0119 conflicting implementations of trait `Foo` |

## 第 22 章 闭包

| 文件与围栏行号 | 结果 | 首条诊断 |
| --- | --- | --- |
| [22.2 move 关键字.md:49](docs/%E7%AC%AC%2022%20%E7%AB%A0%20%E9%97%AD%E5%8C%85/22.2%20move%20%E5%85%B3%E9%94%AE%E5%AD%97.md#L49) | 预期失败 | E0373 closure may outlive the current function, but it borrows `x`, which is owned by the current function |
| [22.3 Fn_FnMut_FnOnce.md:117](docs/%E7%AC%AC%2022%20%E7%AB%A0%20%E9%97%AD%E5%8C%85/22.3%20Fn_FnMut_FnOnce.md#L117) | 预期失败 | E0382 use of moved value: `c` |
| [22.3 Fn_FnMut_FnOnce.md:172](docs/%E7%AC%AC%2022%20%E7%AB%A0%20%E9%97%AD%E5%8C%85/22.3%20Fn_FnMut_FnOnce.md#L172) | 预期失败 | E0594 cannot assign to `count`, as it is a captured variable in a `Fn` closure |
| [22.4 闭包与泛型.md:50](docs/%E7%AC%AC%2022%20%E7%AB%A0%20%E9%97%AD%E5%8C%85/22.4%20%E9%97%AD%E5%8C%85%E4%B8%8E%E6%B3%9B%E5%9E%8B.md#L50) | 预期失败 | E0308 mismatched types |
| [22.4 闭包与泛型.md:93](docs/%E7%AC%AC%2022%20%E7%AB%A0%20%E9%97%AD%E5%8C%85/22.4%20%E9%97%AD%E5%8C%85%E4%B8%8E%E6%B3%9B%E5%9E%8B.md#L93) | 预期失败 | E0308 mismatched types |
| [22.4 闭包与泛型.md:156](docs/%E7%AC%AC%2022%20%E7%AB%A0%20%E9%97%AD%E5%8C%85/22.4%20%E9%97%AD%E5%8C%85%E4%B8%8E%E6%B3%9B%E5%9E%8B.md#L156) | 预期失败 | E0308 mismatched types |
| [22.4 闭包与泛型.md:213](docs/%E7%AC%AC%2022%20%E7%AB%A0%20%E9%97%AD%E5%8C%85/22.4%20%E9%97%AD%E5%8C%85%E4%B8%8E%E6%B3%9B%E5%9E%8B.md#L213) | 预期失败 | E0308 `if` and `else` have incompatible types |
| [22.5 闭包与生命周期.md:48](docs/%E7%AC%AC%2022%20%E7%AB%A0%20%E9%97%AD%E5%8C%85/22.5%20%E9%97%AD%E5%8C%85%E4%B8%8E%E7%94%9F%E5%91%BD%E5%91%A8%E6%9C%9F.md#L48) | 预期失败 | E0597 `text` does not live long enough |
| [22.5 闭包与生命周期.md:88](docs/%E7%AC%AC%2022%20%E7%AB%A0%20%E9%97%AD%E5%8C%85/22.5%20%E9%97%AD%E5%8C%85%E4%B8%8E%E7%94%9F%E5%91%BD%E5%91%A8%E6%9C%9F.md#L88) | 预期失败 | E0597 `local` does not live long enough |
| [22.5 闭包与生命周期.md:161](docs/%E7%AC%AC%2022%20%E7%AB%A0%20%E9%97%AD%E5%8C%85/22.5%20%E9%97%AD%E5%8C%85%E4%B8%8E%E7%94%9F%E5%91%BD%E5%91%A8%E6%9C%9F.md#L161) | 预期失败 | lifetime may not live long enough |
| [index.md:101](docs/%E7%AC%AC%2022%20%E7%AB%A0%20%E9%97%AD%E5%8C%85/index.md#L101) | 预期失败 | E0434 can't capture dynamic environment in a fn item |

## 第 23 章 动态分派和静态分派

| 文件与围栏行号 | 结果 | 首条诊断 |
| --- | --- | --- |
| [23.2 object safe.md:93](docs/%E7%AC%AC%2023%20%E7%AB%A0%20%E5%8A%A8%E6%80%81%E5%88%86%E6%B4%BE%E5%92%8C%E9%9D%99%E6%80%81%E5%88%86%E6%B4%BE/23.2%20object%20safe.md#L93) | 预期失败 | the `foo2` method cannot be invoked on a trait object |
| [23.2 object safe.md:158](docs/%E7%AC%AC%2023%20%E7%AB%A0%20%E5%8A%A8%E6%80%81%E5%88%86%E6%B4%BE%E5%92%8C%E9%9D%99%E6%80%81%E5%88%86%E6%B4%BE/23.2%20object%20safe.md#L158) | 预期失败 | E0038 the trait `Clone` is not dyn compatible |
| [23.2 object safe.md:185](docs/%E7%AC%AC%2023%20%E7%AB%A0%20%E5%8A%A8%E6%80%81%E5%88%86%E6%B4%BE%E5%92%8C%E9%9D%99%E6%80%81%E5%88%86%E6%B4%BE/23.2%20object%20safe.md#L185) | 预期失败 | E0038 the trait `Double` is not dyn compatible |
| [23.2 object safe.md:262](docs/%E7%AC%AC%2023%20%E7%AB%A0%20%E5%8A%A8%E6%80%81%E5%88%86%E6%B4%BE%E5%92%8C%E9%9D%99%E6%80%81%E5%88%86%E6%B4%BE/23.2%20object%20safe.md#L262) | 预期失败 | E0038 the trait `SomeTrait` is not dyn compatible |
| [23.2 object safe.md:309](docs/%E7%AC%AC%2023%20%E7%AB%A0%20%E5%8A%A8%E6%80%81%E5%88%86%E6%B4%BE%E5%92%8C%E9%9D%99%E6%80%81%E5%88%86%E6%B4%BE/23.2%20object%20safe.md#L309) | 预期失败 | E0038 the trait `Shape` is not dyn compatible |
| [23.2 object safe.md:345](docs/%E7%AC%AC%2023%20%E7%AB%A0%20%E5%8A%A8%E6%80%81%E5%88%86%E6%B4%BE%E5%92%8C%E9%9D%99%E6%80%81%E5%88%86%E6%B4%BE/23.2%20object%20safe.md#L345) | 预期失败 | E0038 the trait `Loader` is not dyn compatible |
| [23.3 impl trait.md:112](docs/%E7%AC%AC%2023%20%E7%AB%A0%20%E5%8A%A8%E6%80%81%E5%88%86%E6%B4%BE%E5%92%8C%E9%9D%99%E6%80%81%E5%88%86%E6%B4%BE/23.3%20impl%20trait.md#L112) | 预期失败 | E0782 expected a type, found a trait |
| [23.3 impl trait.md:158](docs/%E7%AC%AC%2023%20%E7%AB%A0%20%E5%8A%A8%E6%80%81%E5%88%86%E6%B4%BE%E5%92%8C%E9%9D%99%E6%80%81%E5%88%86%E6%B4%BE/23.3%20impl%20trait.md#L158) | 预期失败 | E0308 mismatched types |
| [23.3 impl trait.md:255](docs/%E7%AC%AC%2023%20%E7%AB%A0%20%E5%8A%A8%E6%80%81%E5%88%86%E6%B4%BE%E5%92%8C%E9%9D%99%E6%80%81%E5%88%86%E6%B4%BE/23.3%20impl%20trait.md#L255) | 预期失败 | E0308 `if` and `else` have incompatible types |
| [23.3 impl trait.md:323](docs/%E7%AC%AC%2023%20%E7%AB%A0%20%E5%8A%A8%E6%80%81%E5%88%86%E6%B4%BE%E5%92%8C%E9%9D%99%E6%80%81%E5%88%86%E6%B4%BE/23.3%20impl%20trait.md#L323) | 预期失败 | E0597 `label` does not live long enough |
| [23.3 impl trait.md:394](docs/%E7%AC%AC%2023%20%E7%AB%A0%20%E5%8A%A8%E6%80%81%E5%88%86%E6%B4%BE%E5%92%8C%E9%9D%99%E6%80%81%E5%88%86%E6%B4%BE/23.3%20impl%20trait.md#L394) | Nightly 配置 | 代码块指定 Nightly，未用稳定版编译 |
| [index.md:107](docs/%E7%AC%AC%2023%20%E7%AB%A0%20%E5%8A%A8%E6%80%81%E5%88%86%E6%B4%BE%E5%92%8C%E9%9D%99%E6%80%81%E5%88%86%E6%B4%BE/index.md#L107) | 预期失败 | E0782 expected a type, found a trait |

## 第 24 章 集合与迭代器

| 文件与围栏行号 | 结果 | 首条诊断 |
| --- | --- | --- |
| [24.1 集合.md:469](docs/%E7%AC%AC%2024%20%E7%AB%A0%20%E9%9B%86%E5%90%88%E4%B8%8E%E8%BF%AD%E4%BB%A3%E5%99%A8/24.1%20%E9%9B%86%E5%90%88.md#L469) | 预期失败 | E0499 cannot borrow `scores` as mutable more than once at a time |
| [24.2 迭代器.md:124](docs/%E7%AC%AC%2024%20%E7%AB%A0%20%E9%9B%86%E5%90%88%E4%B8%8E%E8%BF%AD%E4%BB%A3%E5%99%A8/24.2%20%E8%BF%AD%E4%BB%A3%E5%99%A8.md#L124) | 预期失败 | E0382 borrow of moved value: `toys` |
| [24.2 迭代器.md:552](docs/%E7%AC%AC%2024%20%E7%AB%A0%20%E9%9B%86%E5%90%88%E4%B8%8E%E8%BF%AD%E4%BB%A3%E5%99%A8/24.2%20%E8%BF%AD%E4%BB%A3%E5%99%A8.md#L552) | 预期失败 | E0308 mismatched types |

## 第 25 章 协程

| 文件与围栏行号 | 结果 | 首条诊断 |
| --- | --- | --- |
| [25.1 基础简介.md:49](docs/%E7%AC%AC%2025%20%E7%AB%A0%20%E5%8D%8F%E7%A8%8B/25.1%20%E5%9F%BA%E7%A1%80%E7%AE%80%E4%BB%8B.md#L49) | 预期失败 | expected identifier, found reserved keyword `gen` |
| [25.1 基础简介.md:90](docs/%E7%AC%AC%2025%20%E7%AB%A0%20%E5%8D%8F%E7%A8%8B/25.1%20%E5%9F%BA%E7%A1%80%E7%AE%80%E4%BB%8B.md#L90) | Nightly 配置 | 代码块指定 Nightly，未用稳定版编译 |
| [25.1 基础简介.md:125](docs/%E7%AC%AC%2025%20%E7%AB%A0%20%E5%8D%8F%E7%A8%8B/25.1%20%E5%9F%BA%E7%A1%80%E7%AE%80%E4%BB%8B.md#L125) | Nightly 配置 | 代码块指定 Nightly，未用稳定版编译 |
| [25.1 基础简介.md:156](docs/%E7%AC%AC%2025%20%E7%AB%A0%20%E5%8D%8F%E7%A8%8B/25.1%20%E5%9F%BA%E7%A1%80%E7%AE%80%E4%BB%8B.md#L156) | Nightly 配置 | 代码块指定 Nightly，未用稳定版编译 |
| [25.1 基础简介.md:246](docs/%E7%AC%AC%2025%20%E7%AB%A0%20%E5%8D%8F%E7%A8%8B/25.1%20%E5%9F%BA%E7%A1%80%E7%AE%80%E4%BB%8B.md#L246) | Nightly 配置 | 代码块指定 Nightly，未用稳定版编译 |
| [25.4 协程.md:108](docs/%E7%AC%AC%2025%20%E7%AB%A0%20%E5%8D%8F%E7%A8%8B/25.4%20%E5%8D%8F%E7%A8%8B.md#L108) | Nightly 配置 | 代码块指定 Nightly，未用稳定版编译 |
| [25.4 协程.md:230](docs/%E7%AC%AC%2025%20%E7%AB%A0%20%E5%8D%8F%E7%A8%8B/25.4%20%E5%8D%8F%E7%A8%8B.md#L230) | Nightly 配置 | 代码块指定 Nightly，未用稳定版编译 |
| [25.4 协程.md:307](docs/%E7%AC%AC%2025%20%E7%AB%A0%20%E5%8D%8F%E7%A8%8B/25.4%20%E5%8D%8F%E7%A8%8B.md#L307) | Nightly 配置 | 代码块指定 Nightly，未用稳定版编译 |
| [25.5 异步.md:416](docs/%E7%AC%AC%2025%20%E7%AB%A0%20%E5%8D%8F%E7%A8%8B/25.5%20%E5%BC%82%E6%AD%A5.md#L416) | Cargo 依赖 | 需要配套 Cargo 项目，未独立编译；依赖：tokio |
| [25.6 Coroutine 与 Future.md:38](docs/%E7%AC%AC%2025%20%E7%AB%A0%20%E5%8D%8F%E7%A8%8B/25.6%20Coroutine%20%E4%B8%8E%20Future.md#L38) | 预期失败 | E0658 use of unstable library feature `coroutine_trait` |
| [25.7 异步闭包.md:121](docs/%E7%AC%AC%2025%20%E7%AB%A0%20%E5%8D%8F%E7%A8%8B/25.7%20%E5%BC%82%E6%AD%A5%E9%97%AD%E5%8C%85.md#L121) | 预期失败 | lifetime may not live long enough |
| [25.7 异步闭包.md:220](docs/%E7%AC%AC%2025%20%E7%AB%A0%20%E5%8D%8F%E7%A8%8B/25.7%20%E5%BC%82%E6%AD%A5%E9%97%AD%E5%8C%85.md#L220) | 预期失败 | E0038 the trait `AsyncFn` is not dyn compatible |
| [25.7 异步闭包.md:259](docs/%E7%AC%AC%2025%20%E7%AB%A0%20%E5%8D%8F%E7%A8%8B/25.7%20%E5%BC%82%E6%AD%A5%E9%97%AD%E5%8C%85.md#L259) | 预期失败 | future cannot be sent between threads safely |

## 第 26 章 标准库简介

| 文件与围栏行号 | 结果 | 首条诊断 |
| --- | --- | --- |
| [26.2 运算符重载.md:239](docs/%E7%AC%AC%2026%20%E7%AB%A0%20%E6%A0%87%E5%87%86%E5%BA%93%E7%AE%80%E4%BB%8B/26.2%20%E8%BF%90%E7%AE%97%E7%AC%A6%E9%87%8D%E8%BD%BD.md#L239) | 预期失败 | E0117 only traits defined in the current crate can be implemented for primitive types |

## 第 27 章 线程安全（第四部分 线程安全）

| 文件与围栏行号 | 结果 | 首条诊断 |
| --- | --- | --- |
| [27.1 什么是线程.md:130](docs/%E7%AC%AC%2027%20%E7%AB%A0%20%E7%BA%BF%E7%A8%8B%E5%AE%89%E5%85%A8%EF%BC%88%E7%AC%AC%E5%9B%9B%E9%83%A8%E5%88%86%20%E7%BA%BF%E7%A8%8B%E5%AE%89%E5%85%A8%EF%BC%89/27.1%20%E4%BB%80%E4%B9%88%E6%98%AF%E7%BA%BF%E7%A8%8B.md#L130) | 预期失败 | E0499 cannot borrow `num` as mutable more than once at a time |
| [27.3 免数据竞争.md:17](docs/%E7%AC%AC%2027%20%E7%AB%A0%20%E7%BA%BF%E7%A8%8B%E5%AE%89%E5%85%A8%EF%BC%88%E7%AC%AC%E5%9B%9B%E9%83%A8%E5%88%86%20%E7%BA%BF%E7%A8%8B%E5%AE%89%E5%85%A8%EF%BC%89/27.3%20%E5%85%8D%E6%95%B0%E6%8D%AE%E7%AB%9E%E4%BA%89.md#L17) | 预期失败 | E0373 closure may outlive the current function, but it borrows `health`, which is owned by the current function |
| [27.3 免数据竞争.md:52](docs/%E7%AC%AC%2027%20%E7%AB%A0%20%E7%BA%BF%E7%A8%8B%E5%AE%89%E5%85%A8%EF%BC%88%E7%AC%AC%E5%9B%9B%E9%83%A8%E5%88%86%20%E7%BA%BF%E7%A8%8B%E5%AE%89%E5%85%A8%EF%BC%89/27.3%20%E5%85%8D%E6%95%B0%E6%8D%AE%E7%AB%9E%E4%BA%89.md#L52) | 预期失败 | E0373 closure may outlive the current function, but it borrows `values`, which is owned by the current function |
| [27.3 免数据竞争.md:63](docs/%E7%AC%AC%2027%20%E7%AB%A0%20%E7%BA%BF%E7%A8%8B%E5%AE%89%E5%85%A8%EF%BC%88%E7%AC%AC%E5%9B%9B%E9%83%A8%E5%88%86%20%E7%BA%BF%E7%A8%8B%E5%AE%89%E5%85%A8%EF%BC%89/27.3%20%E5%85%8D%E6%95%B0%E6%8D%AE%E7%AB%9E%E4%BA%89.md#L63) | 预期失败 | E0382 borrow of moved value: `values` |

## 第 28 章 详解 Send 和 Sync

| 文件与围栏行号 | 结果 | 首条诊断 |
| --- | --- | --- |
| [28.1 什么是 Send.md:58](docs/%E7%AC%AC%2028%20%E7%AB%A0%20%E8%AF%A6%E8%A7%A3%20Send%20%E5%92%8C%20Sync/28.1%20%E4%BB%80%E4%B9%88%E6%98%AF%20Send.md#L58) | 预期失败 | E0277 `Rc&lt;i32&gt;` cannot be sent between threads safely |
| [28.1 什么是 Send.md:94](docs/%E7%AC%AC%2028%20%E7%AB%A0%20%E8%AF%A6%E8%A7%A3%20Send%20%E5%92%8C%20Sync/28.1%20%E4%BB%80%E4%B9%88%E6%98%AF%20Send.md#L94) | 预期失败 | E0277 `std::sync::MutexGuard&lt;'_, i32&gt;` cannot be sent between threads safely |
| [28.2 什么是 Sync.md:28](docs/%E7%AC%AC%2028%20%E7%AB%A0%20%E8%AF%A6%E8%A7%A3%20Send%20%E5%92%8C%20Sync/28.2%20%E4%BB%80%E4%B9%88%E6%98%AF%20Sync.md#L28) | 预期失败 | E0277 `Cell&lt;i32&gt;` cannot be shared between threads safely |
| [28.3 自动推理.md:49](docs/%E7%AC%AC%2028%20%E7%AB%A0%20%E8%AF%A6%E8%A7%A3%20Send%20%E5%92%8C%20Sync/28.3%20%E8%87%AA%E5%8A%A8%E6%8E%A8%E7%90%86.md#L49) | 预期失败 | E0277 `Rc&lt;i32&gt;` cannot be sent between threads safely |
| [28.3 自动推理.md:71](docs/%E7%AC%AC%2028%20%E7%AB%A0%20%E8%AF%A6%E8%A7%A3%20Send%20%E5%92%8C%20Sync/28.3%20%E8%87%AA%E5%8A%A8%E6%8E%A8%E7%90%86.md#L71) | Nightly 配置 | 代码块指定 Nightly，未用稳定版编译 |
| [28.3 自动推理.md:92](docs/%E7%AC%AC%2028%20%E7%AB%A0%20%E8%AF%A6%E8%A7%A3%20Send%20%E5%92%8C%20Sync/28.3%20%E8%87%AA%E5%8A%A8%E6%8E%A8%E7%90%86.md#L92) | 预期失败 | E0277 `Rc&lt;()&gt;` cannot be sent between threads safely |
| [28.4 小结.md:52](docs/%E7%AC%AC%2028%20%E7%AB%A0%20%E8%AF%A6%E8%A7%A3%20Send%20%E5%92%8C%20Sync/28.4%20%E5%B0%8F%E7%BB%93.md#L52) | 预期失败 | future cannot be sent between threads safely |

## 第 29 章 状态共享

| 文件与围栏行号 | 结果 | 首条诊断 |
| --- | --- | --- |
| [29.1 Arc.md:96](docs/%E7%AC%AC%2029%20%E7%AB%A0%20%E7%8A%B6%E6%80%81%E5%85%B1%E4%BA%AB/29.1%20Arc.md#L96) | 预期失败 | E0596 cannot borrow data in an `Arc` as mutable |
| [29.8 全局变量.md:23](docs/%E7%AC%AC%2029%20%E7%AB%A0%20%E7%8A%B6%E6%80%81%E5%85%B1%E4%BA%AB/29.8%20%E5%85%A8%E5%B1%80%E5%8F%98%E9%87%8F.md#L23) | 预期失败 | E0133 use of mutable static is unsafe and requires unsafe function or block |
| [29.8 全局变量.md:47](docs/%E7%AC%AC%2029%20%E7%AB%A0%20%E7%8A%B6%E6%80%81%E5%85%B1%E4%BA%AB/29.8%20%E5%85%A8%E5%B1%80%E5%8F%98%E9%87%8F.md#L47) | 预期失败 | E0277 `Cell&lt;i32&gt;` cannot be shared between threads safely |

## 第 31 章 第三方并行开发库

| 文件与围栏行号 | 结果 | 首条诊断 |
| --- | --- | --- |
| [31.1 threadpool.md:27](docs/%E7%AC%AC%2031%20%E7%AB%A0%20%E7%AC%AC%E4%B8%89%E6%96%B9%E5%B9%B6%E8%A1%8C%E5%BC%80%E5%8F%91%E5%BA%93/31.1%20threadpool.md#L27) | Cargo 依赖 | 需要配套 Cargo 项目，未独立编译；依赖：threadpool |
| [31.1 threadpool.md:63](docs/%E7%AC%AC%2031%20%E7%AB%A0%20%E7%AC%AC%E4%B8%89%E6%96%B9%E5%B9%B6%E8%A1%8C%E5%BC%80%E5%8F%91%E5%BA%93/31.1%20threadpool.md#L63) | Cargo 依赖 | 需要配套 Cargo 项目，未独立编译；依赖：threadpool |
| [31.2 scoped-threadpool.md:37](docs/%E7%AC%AC%2031%20%E7%AB%A0%20%E7%AC%AC%E4%B8%89%E6%96%B9%E5%B9%B6%E8%A1%8C%E5%BC%80%E5%8F%91%E5%BA%93/31.2%20scoped-threadpool.md#L37) | Cargo 依赖 | 需要配套 Cargo 项目，未独立编译；依赖：scoped_threadpool |
| [31.2 scoped-threadpool.md:93](docs/%E7%AC%AC%2031%20%E7%AB%A0%20%E7%AC%AC%E4%B8%89%E6%96%B9%E5%B9%B6%E8%A1%8C%E5%BC%80%E5%8F%91%E5%BA%93/31.2%20scoped-threadpool.md#L93) | Cargo 依赖 | 需要配套 Cargo 项目，未独立编译；依赖：scoped_threadpool |
| [31.3 parking_lot.md:15](docs/%E7%AC%AC%2031%20%E7%AB%A0%20%E7%AC%AC%E4%B8%89%E6%96%B9%E5%B9%B6%E8%A1%8C%E5%BC%80%E5%8F%91%E5%BA%93/31.3%20parking_lot.md#L15) | Cargo 依赖 | 需要配套 Cargo 项目，未独立编译；依赖：parking_lot |
| [31.3 parking_lot.md:60](docs/%E7%AC%AC%2031%20%E7%AB%A0%20%E7%AC%AC%E4%B8%89%E6%96%B9%E5%B9%B6%E8%A1%8C%E5%BC%80%E5%8F%91%E5%BA%93/31.3%20parking_lot.md#L60) | Cargo 依赖 | 需要配套 Cargo 项目，未独立编译；依赖：parking_lot |
| [31.3 parking_lot.md:86](docs/%E7%AC%AC%2031%20%E7%AB%A0%20%E7%AC%AC%E4%B8%89%E6%96%B9%E5%B9%B6%E8%A1%8C%E5%BC%80%E5%8F%91%E5%BA%93/31.3%20parking_lot.md#L86) | Cargo 依赖 | 需要配套 Cargo 项目，未独立编译；依赖：parking_lot |
| [31.4 crossbeam.md:28](docs/%E7%AC%AC%2031%20%E7%AB%A0%20%E7%AC%AC%E4%B8%89%E6%96%B9%E5%B9%B6%E8%A1%8C%E5%BC%80%E5%8F%91%E5%BA%93/31.4%20crossbeam.md#L28) | Cargo 依赖 | 需要配套 Cargo 项目，未独立编译；依赖：crossbeam-channel |
| [31.4 crossbeam.md:53](docs/%E7%AC%AC%2031%20%E7%AB%A0%20%E7%AC%AC%E4%B8%89%E6%96%B9%E5%B9%B6%E8%A1%8C%E5%BC%80%E5%8F%91%E5%BA%93/31.4%20crossbeam.md#L53) | Cargo 依赖 | 需要配套 Cargo 项目，未独立编译；依赖：crossbeam-channel |
| [31.4 crossbeam.md:103](docs/%E7%AC%AC%2031%20%E7%AB%A0%20%E7%AC%AC%E4%B8%89%E6%96%B9%E5%B9%B6%E8%A1%8C%E5%BC%80%E5%8F%91%E5%BA%93/31.4%20crossbeam.md#L103) | Cargo 依赖 | 需要配套 Cargo 项目，未独立编译；依赖：crossbeam-channel |
| [31.4 crossbeam.md:134](docs/%E7%AC%AC%2031%20%E7%AB%A0%20%E7%AC%AC%E4%B8%89%E6%96%B9%E5%B9%B6%E8%A1%8C%E5%BC%80%E5%8F%91%E5%BA%93/31.4%20crossbeam.md#L134) | Cargo 依赖 | 需要配套 Cargo 项目，未独立编译；依赖：crossbeam-channel |
| [31.5 rayon.md:60](docs/%E7%AC%AC%2031%20%E7%AB%A0%20%E7%AC%AC%E4%B8%89%E6%96%B9%E5%B9%B6%E8%A1%8C%E5%BC%80%E5%8F%91%E5%BA%93/31.5%20rayon.md#L60) | Cargo 依赖 | 需要配套 Cargo 项目，未独立编译；依赖：rayon |
| [31.5 rayon.md:86](docs/%E7%AC%AC%2031%20%E7%AB%A0%20%E7%AC%AC%E4%B8%89%E6%96%B9%E5%B9%B6%E8%A1%8C%E5%BC%80%E5%8F%91%E5%BA%93/31.5%20rayon.md#L86) | Cargo 依赖 | 需要配套 Cargo 项目，未独立编译；依赖：rayon |
| [31.5 rayon.md:114](docs/%E7%AC%AC%2031%20%E7%AB%A0%20%E7%AC%AC%E4%B8%89%E6%96%B9%E5%B9%B6%E8%A1%8C%E5%BC%80%E5%8F%91%E5%BA%93/31.5%20rayon.md#L114) | Cargo 依赖 | 需要配套 Cargo 项目，未独立编译；依赖：rayon |
| [31.5 rayon.md:137](docs/%E7%AC%AC%2031%20%E7%AB%A0%20%E7%AC%AC%E4%B8%89%E6%96%B9%E5%B9%B6%E8%A1%8C%E5%BC%80%E5%8F%91%E5%BA%93/31.5%20rayon.md#L137) | Cargo 依赖 | 需要配套 Cargo 项目，未独立编译；依赖：rayon |
| [31.5 rayon.md:158](docs/%E7%AC%AC%2031%20%E7%AB%A0%20%E7%AC%AC%E4%B8%89%E6%96%B9%E5%B9%B6%E8%A1%8C%E5%BC%80%E5%8F%91%E5%BA%93/31.5%20rayon.md#L158) | Cargo 依赖 | 需要配套 Cargo 项目，未独立编译；依赖：rayon |
| [31.5 rayon.md:208](docs/%E7%AC%AC%2031%20%E7%AB%A0%20%E7%AC%AC%E4%B8%89%E6%96%B9%E5%B9%B6%E8%A1%8C%E5%BC%80%E5%8F%91%E5%BA%93/31.5%20rayon.md#L208) | 预期失败 | E0499 cannot borrow `values` as mutable more than once at a time |

## 第 32 章 项目和模块（第五部分 实用设施）

| 文件与围栏行号 | 结果 | 首条诊断 |
| --- | --- | --- |
| [32.1 cargo.md:123](docs/%E7%AC%AC%2032%20%E7%AB%A0%20%E9%A1%B9%E7%9B%AE%E5%92%8C%E6%A8%A1%E5%9D%97%EF%BC%88%E7%AC%AC%E4%BA%94%E9%83%A8%E5%88%86%20%E5%AE%9E%E7%94%A8%E8%AE%BE%E6%96%BD%EF%BC%89/32.1%20cargo.md#L123) | Cargo 依赖 | 需要配套 Cargo 项目，未独立编译；依赖：good_bye |
| [32.2 项目配置.md:475](docs/%E7%AC%AC%2032%20%E7%AB%A0%20%E9%A1%B9%E7%9B%AE%E5%92%8C%E6%A8%A1%E5%9D%97%EF%BC%88%E7%AC%AC%E4%BA%94%E9%83%A8%E5%88%86%20%E5%AE%9E%E7%94%A8%E8%AE%BE%E6%96%BD%EF%BC%89/32.2%20%E9%A1%B9%E7%9B%AE%E9%85%8D%E7%BD%AE.md#L475) | Cargo 依赖 | 需要配套 Cargo 项目，未独立编译；依赖：chrono |
| [32.2 项目配置.md:549](docs/%E7%AC%AC%2032%20%E7%AB%A0%20%E9%A1%B9%E7%9B%AE%E5%92%8C%E6%A8%A1%E5%9D%97%EF%BC%88%E7%AC%AC%E4%BA%94%E9%83%A8%E5%88%86%20%E5%AE%9E%E7%94%A8%E8%AE%BE%E6%96%BD%EF%BC%89/32.2%20%E9%A1%B9%E7%9B%AE%E9%85%8D%E7%BD%AE.md#L549) | Cargo 依赖 | 需要配套 Cargo 项目，未独立编译 |
| [32.3 模块管理.md:92](docs/%E7%AC%AC%2032%20%E7%AB%A0%20%E9%A1%B9%E7%9B%AE%E5%92%8C%E6%A8%A1%E5%9D%97%EF%BC%88%E7%AC%AC%E4%BA%94%E9%83%A8%E5%88%86%20%E5%AE%9E%E7%94%A8%E8%AE%BE%E6%96%BD%EF%BC%89/32.3%20%E6%A8%A1%E5%9D%97%E7%AE%A1%E7%90%86.md#L92) | 显式忽略 | 代码块标记为 ignore |
| [32.3 模块管理.md:112](docs/%E7%AC%AC%2032%20%E7%AB%A0%20%E9%A1%B9%E7%9B%AE%E5%92%8C%E6%A8%A1%E5%9D%97%EF%BC%88%E7%AC%AC%E4%BA%94%E9%83%A8%E5%88%86%20%E5%AE%9E%E7%94%A8%E8%AE%BE%E6%96%BD%EF%BC%89/32.3%20%E6%A8%A1%E5%9D%97%E7%AE%A1%E7%90%86.md#L112) | 显式忽略 | 代码块标记为 ignore |
| [32.3 模块管理.md:238](docs/%E7%AC%AC%2032%20%E7%AB%A0%20%E9%A1%B9%E7%9B%AE%E5%92%8C%E6%A8%A1%E5%9D%97%EF%BC%88%E7%AC%AC%E4%BA%94%E9%83%A8%E5%88%86%20%E5%AE%9E%E7%94%A8%E8%AE%BE%E6%96%BD%EF%BC%89/32.3%20%E6%A8%A1%E5%9D%97%E7%AE%A1%E7%90%86.md#L238) | 预期失败 | E0603 module `plants` is private |

## 第 33 章 错误处理

| 文件与围栏行号 | 结果 | 首条诊断 |
| --- | --- | --- |
| [33.1 基本错误处理.md:43](docs/%E7%AC%AC%2033%20%E7%AB%A0%20%E9%94%99%E8%AF%AF%E5%A4%84%E7%90%86/33.1%20%E5%9F%BA%E6%9C%AC%E9%94%99%E8%AF%AF%E5%A4%84%E7%90%86.md#L43) | 预期失败 | E0277 the type `str` cannot be indexed by `std::ops::RangeFrom&lt;Option&lt;usize&gt;&gt;` |
| [33.3 问号运算符.md:131](docs/%E7%AC%AC%2033%20%E7%AB%A0%20%E9%94%99%E8%AF%AF%E5%A4%84%E7%90%86/33.3%20%E9%97%AE%E5%8F%B7%E8%BF%90%E7%AE%97%E7%AC%A6.md#L131) | 预期失败 | E0277 `?` couldn't convert the error to `String` |
| [33.3 问号运算符.md:255](docs/%E7%AC%AC%2033%20%E7%AB%A0%20%E9%94%99%E8%AF%AF%E5%A4%84%E7%90%86/33.3%20%E9%97%AE%E5%8F%B7%E8%BF%90%E7%AE%97%E7%AC%A6.md#L255) | Nightly 配置 | 代码块指定 Nightly，未用稳定版编译 |
| [33.4 main 函数中使用问号运算符.md:9](docs/%E7%AC%AC%2033%20%E7%AB%A0%20%E9%94%99%E8%AF%AF%E5%A4%84%E7%90%86/33.4%20main%20%E5%87%BD%E6%95%B0%E4%B8%AD%E4%BD%BF%E7%94%A8%E9%97%AE%E5%8F%B7%E8%BF%90%E7%AE%97%E7%AC%A6.md#L9) | 预期失败 | E0277 the `?` operator can only be used in a function that returns `Result` or `Option` (or another type that implements `FromResidual`) |
| [33.5 新的 Failure 库.md:44](docs/%E7%AC%AC%2033%20%E7%AB%A0%20%E9%94%99%E8%AF%AF%E5%A4%84%E7%90%86/33.5%20%E6%96%B0%E7%9A%84%20Failure%20%E5%BA%93.md#L44) | Cargo 依赖 | 需要配套 Cargo 项目，未独立编译；依赖：thiserror |
| [33.5 新的 Failure 库.md:76](docs/%E7%AC%AC%2033%20%E7%AB%A0%20%E9%94%99%E8%AF%AF%E5%A4%84%E7%90%86/33.5%20%E6%96%B0%E7%9A%84%20Failure%20%E5%BA%93.md#L76) | Cargo 依赖 | 需要配套 Cargo 项目，未独立编译；依赖：anyhow |

## 第 34 章 FFI

| 文件与围栏行号 | 结果 | 首条诊断 |
| --- | --- | --- |
| [34.3 从 Rust 调用 C 库.md:65](docs/%E7%AC%AC%2034%20%E7%AB%A0%20FFI/34.3%20%E4%BB%8E%20Rust%20%E8%B0%83%E7%94%A8%20C%20%E5%BA%93.md#L65) | 预期失败 | E0133 call to unsafe function `abs` is unsafe and requires unsafe function or block |

## 第 35 章 文档和测试

| 文件与围栏行号 | 结果 | 首条诊断 |
| --- | --- | --- |
| [35.1 文档.md:121](docs/%E7%AC%AC%2035%20%E7%AB%A0%20%E6%96%87%E6%A1%A3%E5%92%8C%E6%B5%8B%E8%AF%95/35.1%20%E6%96%87%E6%A1%A3.md#L121) | 显式忽略 | 代码块标记为 ignore |
| [35.2 测试.md:189](docs/%E7%AC%AC%2035%20%E7%AB%A0%20%E6%96%87%E6%A1%A3%E5%92%8C%E6%B5%8B%E8%AF%95/35.2%20%E6%B5%8B%E8%AF%95.md#L189) | Cargo 依赖 | 需要配套 Cargo 项目，未独立编译；依赖：gcd |
| [35.2 测试.md:214](docs/%E7%AC%AC%2035%20%E7%AB%A0%20%E6%96%87%E6%A1%A3%E5%92%8C%E6%B5%8B%E8%AF%95/35.2%20%E6%B5%8B%E8%AF%95.md#L214) | Nightly 配置 | 代码块指定 Nightly，未用稳定版编译 |
| [35.2 测试.md:334](docs/%E7%AC%AC%2035%20%E7%AB%A0%20%E6%96%87%E6%A1%A3%E5%92%8C%E6%B5%8B%E8%AF%95/35.2%20%E6%B5%8B%E8%AF%95.md#L334) | Cargo 依赖 | 需要配套 Cargo 项目，未独立编译；依赖：gcd |
| [35.3 读懂警告.md:94](docs/%E7%AC%AC%2035%20%E7%AB%A0%20%E6%96%87%E6%A1%A3%E5%92%8C%E6%B5%8B%E8%AF%95/35.3%20%E8%AF%BB%E6%87%82%E8%AD%A6%E5%91%8A.md#L94) | 预期失败 | unused_variables unused variable: `pears` |

## notes

| 文件与围栏行号 | 结果 | 首条诊断 |
| --- | --- | --- |
| [marker trait.md:119](docs/notes/marker%20trait.md#L119) | 预期失败 | E0277 `Rc&lt;i32&gt;` cannot be sent between threads safely |
| [关于类型的简短说明.md:94](docs/notes/%E5%85%B3%E4%BA%8E%E7%B1%BB%E5%9E%8B%E7%9A%84%E7%AE%80%E7%9F%AD%E8%AF%B4%E6%98%8E.md#L94) | 预期失败 | E0277 the size for values of type `str` cannot be known at compilation time |
| [关于类型的简短说明.md:181](docs/notes/%E5%85%B3%E4%BA%8E%E7%B1%BB%E5%9E%8B%E7%9A%84%E7%AE%80%E7%9F%AD%E8%AF%B4%E6%98%8E.md#L181) | 预期失败 | E0382 borrow of moved value: `a` |
| [指针.md:36](docs/notes/%E6%8C%87%E9%92%88.md#L36) | 预期失败 | E0597 `x` does not live long enough |
| [详解所有权和借用.md:278](docs/notes/%E8%AF%A6%E8%A7%A3%E6%89%80%E6%9C%89%E6%9D%83%E5%92%8C%E5%80%9F%E7%94%A8.md#L278) | 预期失败 | E0382 borrow of moved value: `v` |
| [详解所有权和借用.md:447](docs/notes/%E8%AF%A6%E8%A7%A3%E6%89%80%E6%9C%89%E6%9D%83%E5%92%8C%E5%80%9F%E7%94%A8.md#L447) | 预期失败 | E0382 borrow of moved value: `s1` |
| [详解所有权和借用.md:529](docs/notes/%E8%AF%A6%E8%A7%A3%E6%89%80%E6%9C%89%E6%9D%83%E5%92%8C%E5%80%9F%E7%94%A8.md#L529) | 预期失败 | E0382 borrow of moved value: `s1` |
| [详解所有权和借用.md:659](docs/notes/%E8%AF%A6%E8%A7%A3%E6%89%80%E6%9C%89%E6%9D%83%E5%92%8C%E5%80%9F%E7%94%A8.md#L659) | 预期失败 | E0382 borrow of moved value: `v` |
| [详解所有权和借用.md:765](docs/notes/%E8%AF%A6%E8%A7%A3%E6%89%80%E6%9C%89%E6%9D%83%E5%92%8C%E5%80%9F%E7%94%A8.md#L765) | 预期失败 | E0596 cannot borrow `x` as mutable, as it is not declared as mutable |
| [详解所有权和借用.md:810](docs/notes/%E8%AF%A6%E8%A7%A3%E6%89%80%E6%9C%89%E6%9D%83%E5%92%8C%E5%80%9F%E7%94%A8.md#L810) | 预期失败 | E0597 `y` does not live long enough |
| [详解所有权和借用.md:833](docs/notes/%E8%AF%A6%E8%A7%A3%E6%89%80%E6%9C%89%E6%9D%83%E5%92%8C%E5%80%9F%E7%94%A8.md#L833) | 预期失败 | E0499 cannot borrow `s` as mutable more than once at a time |
| [详解所有权和借用.md:898](docs/notes/%E8%AF%A6%E8%A7%A3%E6%89%80%E6%9C%89%E6%9D%83%E5%92%8C%E5%80%9F%E7%94%A8.md#L898) | 预期失败 | E0502 cannot borrow `toy` as mutable because it is also borrowed as immutable |
| [错误处理的多种方式.md:352](docs/notes/%E9%94%99%E8%AF%AF%E5%A4%84%E7%90%86%E7%9A%84%E5%A4%9A%E7%A7%8D%E6%96%B9%E5%BC%8F.md#L352) | Cargo 依赖 | 需要配套 Cargo 项目，未独立编译；依赖：thiserror |
| [错误处理的多种方式.md:367](docs/notes/%E9%94%99%E8%AF%AF%E5%A4%84%E7%90%86%E7%9A%84%E5%A4%9A%E7%A7%8D%E6%96%B9%E5%BC%8F.md#L367) | Cargo 依赖 | 需要配套 Cargo 项目，未独立编译；依赖：anyhow、serde_json |

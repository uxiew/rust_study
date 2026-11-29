# awesome rust

::: warning 先读这一段
- 这一页列的**全部是第三方项目**，不属于 Rust 语言或标准库。它们有的很活跃，有的可能已经停止维护——本页**没有逐个核对当前状态**，被列出来不代表推荐。
- 与之相对，**标准库和语言本身的稳定 API** 受 Rust 的稳定性承诺保护：今天能编译的代码，以后的稳定版也能编译。能用标准库解决的问题，初学时优先用标准库。
:::

## 怎样判断一个 crate 还能不能用

```mermaid
flowchart TD
    find["想用某个 crate"] --> a{"crates.io 上最近一次发布<br/>是什么时候？"}
    a -->|"近一两年内"| b{"文档（docs.rs）齐全，<br/>有示例吗？"}
    a -->|"很久以前"| old["先看仓库说明：<br/>是已经完成、还是不再维护？"]
    b -->|"是"| c{"仓库里的问题有人回应吗？<br/>有没有标注 deprecated / archived？"}
    b -->|"否"| risky["学习可以，正式项目要谨慎"]
    c -->|"正常"| ok["可以试用：先写个小例子"]
    c -->|"已归档或弃用"| alt["按说明找替代品"]
    old --> alt
```

| 看什么 | 在哪里看 |
| --- | --- |
| 最近发布日期、下载量 | [crates.io](https://crates.io/) 上该 crate 的页面 |
| 文档和示例 | [docs.rs](https://docs.rs/) |
| 是否已归档、是否有安全公告 | 项目仓库；[RustSec 公告库](https://rustsec.org/) |
| 需要的最低 Rust 版本（MSRV） | `Cargo.toml` 里的 `rust-version`（见 [32.2](../第%2032%20章%20项目和模块（第五部分%20实用设施）/32.2%20项目配置.md)） |

## 按需求找

| 我想做…… | 先看标准库有没有 | 再看本页哪一节 |
| --- | --- | --- |
| 命令行程序 | `std::env::args`、`std::process::ExitCode` | 命令行、终端 |
| 读写 JSON 等格式 | 标准库没有 | 序列化、json |
| 多线程 | `std::thread`、`std::sync`、`std::sync::mpsc` | 多线程、并发 |
| 异步（网络服务） | 语言有 `async`/`await`，但标准库**不带运行时** | 异步、Rust Backend frameworks |
| 网页前端 / WebAssembly | 标准库没有 | Rust frontend frameworks、Wasm |
| 桌面界面 | 标准库没有 | GUI |
| 数据库 | 标准库没有 | ORM |
| 测试 | 内置 `#[test]`（见 [35.2](../第%2035%20章%20文档和测试/35.2%20测试.md)） | 测试 |
| 和其他语言互通 | `extern "C"`（见[第 34 章](../第%2034%20章%20FFI/index.md)） | 与其他语言、node |

更完整、持续更新的清单见社区维护的 [awesome-rust](https://github.com/rust-unofficial/awesome-rust)。

## 清单

Rust 生态系统由许多库和工具组成，可用于构建各种应用程序。其中一些库包括：

## Rust frontend frameworks

- [Leptos](https://github.com/leptos-rs/leptos)

- [Yew](https://github.com/yewstack/yew)

- [Sycamore](https://github.com/sycamore-rs/sycamore)

- [Perseus](https://github.com/framesurge/perseus)

- [Sauron](https://github.com/ivanceras/sauron)

- [MoonZoon](https://github.com/MoonZoon/MoonZoon)

- [Percy](https://github.com/chinedufn/percy)


## Rust Backend frameworks

- [Axum](https://github.com/tokio-rs/axum)

- [salvo](https://github.com/salvo-rs/salvo/)

- [Axum](https://github.com/tokio-rs/axum)

- [Rocket](https://rocket.rs/)

- [Tide](https://github.com/http-rs/tide)

- [Cot](https://github.com/CotApp/cot)

- [Gotham](https://gotham.rs/)

- [seed](https://github.com/seed-rs/seed)

- [Actix Web](https://actix.rs/)

- [Warp](https://github.com/seanmonstar/warp)

- [Loco](https://loco.rs/)

- [Thruster](https://github.com/thruster-rs/Thruster)

- [Dropshot](https://github.com/oxidecomputer/dropshot)

- [Rouille](https://github.com/tomaka/rouille)

## OpenAPI Documentation

- [utoipa](https://github.com/juhaku/utoipa)
  Simple, Fast, Code first and Compile time generated OpenAPI documentation for Rust

## Operating Systems

- [Redox](https://www.redox-os.org/)

- [QuiltOS](https://github.com/QuiltOS/QuiltOS)

- [Rux](https://github.com/sorpaas/rux)

- [Tock](https://github.com/tock/tock)

- [Rust for Linux](https://rust-for-linux.com/)

## Editor

- [helix](https://github.com/helix-editor/helix)

- [zed](https://zed.dev/)

- [lapce](https://lapce.dev/)

## GUI

- [vizia](https://github.com/vizia/vizia)
  Vizia is a crate for building desktop GUI applications.
  https://book.vizia.dev/

- [gpui](https://www.gpui.rs)
  A fast, productive UI framework for Rust from the creators of Zed.
  https://github.com/topics/gpui

- [Iced](https://iced.rs/)
  A cross-platform GUI library for Rust, inspired by Elm

- [Floem](https://github.com/lapce/floem)

- [Vizia](https://github.com/vizia/vizia)

- [Slint](https://slint-ui.com/)
  Slint is a declarative(陈述) GUI toolkit to build native user interfaces for applications that are written in Rust, C++, or JavaScript.

- [Xilem](https://github.com/linebender/xilem/)
  An experimental Rust native UI framework

- [Rui](https://github.com/audulus/rui)

- [Dioxus](https://dioxuslabs.com/)

- [freya](https://github.com/marc2332/freya)

- [egui](https://github.com/emilk/egui)
  An easy-to-use GUI library for Rust

## proxy

- [shadowsocks-rust](https://github.com/shadowsocks/shadowsocks-rust)

## nushell

https://www.nushell.sh/documentation.html
采用 shell 的 Unix 哲学，其中管道将简单的命令连接在一起，并将其引入现代风格的开发。

## 语言

- [pua-lang](https://hub.fastgit.org/flaneur2020/pua-lang)

## servo

- [servo/servo](https://github.com/servo/servo) 是一种现代的、高性能的浏览器引擎，为应用程序和嵌入式使用而开发。

## 终端

- [alacritty](https://github.com/alacritty/alacritty)

## 命令行

- Clap
  用于构建命令行接口，简化了命令行参数的解析和处理。

## 序列化

- [serde](https://github.com/serde-rs/serde)
  一个序列化和反序列化的框架。Serde 极其高效，可以处理各种数据格式，如 JSON、YAML 和 Bincode。

## 多线程

- Rayon
  一个数据并行处理库，用于简化多线程编程。

## 并发

- Crossbeam
  提供了一系列用于并发编程的工具，如通道、原子操作、锁等。

## 异步

- [Tokio](https://github.com/tokio-rs/tokio)
  一个异步运行时，用于编写高性能的网络应用。它提供了事件驱动的非阻塞 I/O 模型。

- Async-std
  提供了类似于标准库的异步版本，用于构建异步应用。

## Wasm

- [https://github.com/yewstack/yew](https://github.com/yewstack/yew)
  Rust / Wasm framework for building client web apps
- [trunk](https://github.com/trunk-rs/trunk)
  Build, bundle & ship your Rust WASM application to the web.

## web 应用

- [Leptos](https://github.com/leptos-rs/leptos)
  Leptos 是一个基于“响应式” ui 概念的前沿全栈 web 框架。这意味着只要底层数据发生变化，UI 就会自动更新。

- [Rocket]
  一个用于构建 web 应用的框架，以简易性和速度著称。提供了宏来简化路由和请求处理。

## ORM

- [Diesel](https://github.com/diesel-rs/diesel)
  一个 ORM（对象关系映射）框架，支持多种数据库后端，如 PostgreSQL、MySQL 和 SQLite。

- [SeaORM](https://github.com/SeaQL/sea-orm)

## rewriting everything in Rust

[I spent six months rewriting everything in Rust](https://www.youtube.com/watch?v=vL2nB1VwX1M)

- [Clap](https://github.com/clap-rs/clap)
- [Bevy](https://github.com/bevyengine/bevy)
- [wgpu](https://github.com/gfx-rs/wgpu)
- [Axum](https://github.com/tokio-rs/axum)
- [Tower](https://github.com/tower-rs/tower)
- [Embassy](https://github.com/embassy-rs/embassy)
- [Rayon](https://github.com/rayon-rs/rayon)
- [nom](https://github.com/rust-bakery/nom)
- [Cargo Lambda](https://github.com/cargo-lambda/cargo-lambda)
- [napi-rs](https://github.com/napi-rs/napi-rs)
- [neon](https://github.com/neon-bindings/neon)
- [Polars](https://github.com/pola-rs/polars)
- [PlanetScale](https://planetscale.com/pricing)
- [serde](https://github.com/serde-rs/serde)
- [sqlx](https://github.com/launchbadge/sqlx)
- [Trunk](https://github.com/trunk-rs/trunk)
- [Yew](https://github.com/yewstack/yew)
- [Leptos](https://github.com/leptos-rs/leptos)
- [Rive](https://github.com/rive-app/rive-wasm)
- [Mux](https://www.mux.com/)

## rust & frontend

[rust-fe](https://github.com/ChandlerVer5/rust-fe)

## node

- [https://github.com/Brooooooklyn/swc-node](https://github.com/Brooooooklyn/swc-node)

## 编译

- [https://github.com/swc-project/swc](https://github.com/swc-project/swc)对标 ts/babel

## 前端工具

- [rust-for-fe](https://github.com/i5ting/learn-rust-for-fe)
  Rust 是未来前端基础设施

- [oxc-project/oxc](https://github.com/oxc-project/oxc)
  A collection of JavaScript tools written in Rust.

- [https://github.com/volta-cli/volta](https://github.com/volta-cli/volta)
  对标 nvm+npm

- [https://github.com/Schniz/fnm](https://github.com/Schniz/fnm)

- [https://github.com/g-plane/browserslist-rs](https://github.com/g-plane/browserslist-rs)
  对标[browserslist](https://github.com/browserslist/browserslist)

- [https://github.com/egoist/dum](https://github.com/egoist/dum)
  An npm scripts runner written in Rust.

## source-map

- [https://github.com/CGQAQ/rusty-source-map](https://github.com/CGQAQ/rusty-source-map)
  对标 [Mozilla/source-map](https://github.com/mozilla/source-map)

## 测试

- [https://github.com/DrSensor/rs-jest](https://github.com/DrSensor/rs-jest)一个用于跑 Rust 单元测试的 jest transformer，安装之后只需要简单配置一下 jest.config.js 即可。很老，可能需要更新

## 打包

- swcpack： SWC 的 bundle 工具，类似于 Webpack

- Deno: JS/TS 的 runtime，但是也提供诸如 linter, code formatter, docs generator, bundle 这些功能， 当然基于 SWC
- Rome： Babel 的作者 Sebastian 创建，目前已经在进行 Rust 重写，基于 rslint_parser([https://github.com/rslint/rslint)，项目代码](https://github.com/rslint/rslint)%EF%BC%8C%E9%A1%B9%E7%9B%AE%E4%BB%A3%E7%A0%81)[https://github.com/rome/tools](https://github.com/rome/tools)
- dprint： 基于 SWC 构建，提供类似 Prettier 的功能，但是比 Prettier 快 30 倍
- Parcel 2: 基于 SWC，打包性能提升 10 倍

- [https://github.com/TypeStrong/ts-node](https://github.com/TypeStrong/ts-node)支持 swc

- [https://github.com/HerringtonDarkholme/vue-compiler](https://github.com/HerringtonDarkholme/vue-compiler)对标 vue-template-compiler
- [https://github.com/rslint/rslint](https://github.com/rslint/rslint)对标 eslint
- [https://github.com/yisibl/resvg-js](https://github.com/yisibl/resvg-js)A high-performance SVG renderer, powered by Rust based resvg and napi-rs.
- [https://napi.rs/](https://napi.rs/)NAPI-RS: a minimal library for building pre-compiled Node.js addons in Rust
- [https://neon-bindings.com/](https://neon-bindings.com/)Neon: Electrify your Node with the power of Rust
- [https://github.com/tauri-apps/tauri](https://github.com/tauri-apps/tauri)Tauri: Electron alternative Tauri written in Rust
- [https://github.com/boa-dev/boa](https://github.com/boa-dev/boa)Boa (JS engine in Rust)

- [https://github.com/image-rs/image-png](https://github.com/image-rs/image-png)PNG decoding and encoding library in pure Rust
- [https://github.com/gfx-rs/wgpu](https://github.com/gfx-rs/wgpu)Safe and portable GPU abstraction in Rust, implementing WebGPU API.
- [https://github.com/rust-analyzer/rust-analyzer](https://github.com/rust-analyzer/rust-analyzer)A Rust compiler front-end for IDEs
- [https://github.com/38/plotters](https://github.com/38/plotters)Plotters is drawing library designed for rendering figures, plots, and charts, in pure rust. Plotters supports various types of back-ends, including bitmap, vector graph, piston window, GTK/Cairo and WebAssembly.
- [https://github.com/djc/askama](https://github.com/djc/askama)Type-safe, compiled Jinja-like templates for Rust
- [https://github.com/facebook/relay/tree/v13.0.0-rc.1/compiler](https://github.com/facebook/relay/tree/v13.0.0-rc.1/compiler)relay compiler was written in rust

- [https://github.com/devongovett/tree-sitter-highlight](https://github.com/devongovett/tree-sitter-highlight)A syntax highlighter for Node powered by Tree Sitter. Written in Rust.
- [https://github.com/g-plane/browserslist-rs](https://github.com/g-plane/browserslist-rs)Rust-ported Browserslist.

## json

- [https://github.com/flo-l/jsonpp-rs](https://github.com/flo-l/jsonpp-rs)

UNIX style tool to pretty print json

## HTML

- [https://github.com/leizongmin/htmlstream-rust](https://github.com/leizongmin/htmlstream-rust)
  Lightweight HTML parser

## css

- [https://github.com/justjavac/postcss-rs](https://github.com/justjavac/postcss-rs)

对标 postcss

- swc-css: SWC 的 CSS parser，类似 PostCSS

- [parcel-bundler/lightningcss](https://github.com/parcel-bundler/lightningcss)
  An extremely fast CSS parser, transformer, bundler, and minifier written in Rust. (github.com)

## 发布

- [shuttle](https://github.com/shuttle-hq/shuttle)
  无需编写任何基础设施文件即可构建和发布后端。

## 与其他语言

- [Rust in Flutter](https://github.com/cunarist/rinf)

## 跨平台

- [Tauri](https://tauri.app/)
- [Robius](https://github.com/project-robius)
- [makepad](https://github.com/makepad/makepad)

## 安装

- [Cargo Binstall](https://github.com/cargo-bins/cargo-binstall)
  提供了一种低复杂度的机制来安装 Rust 二进制文件，作为从源代码构建（通过 Cargo install）或手动下载包的替代方案。

## 交叉编译

现在有了更加方便的方法，那就是 [cargo-zigbuid](https://github.com/rust-cross/cargo-zigbuild)。
[Zig](https://ziglang.org) 是一种通用编程语言和工具链，用于维护健壮、最佳和可重用的软件，而交叉编译是 Zig 的一个卖点。

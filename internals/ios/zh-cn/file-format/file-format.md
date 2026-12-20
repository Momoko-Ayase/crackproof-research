---
description: "Mach-O 映像布局、自定义可执行节及虚拟化初始化条目。"
icon: folder-tree
---

# 文件格式

## Mach-O 布局

受保护的 ARM64 Mach-O 布局包含自定义可执行节 `__objd`，其中存放 VM、虚拟化初始化 wrapper、共享 dispatcher 和重复出现的运行时 helper。初始化表 `__init_offsets` 同时引用虚拟化 wrapper 和普通原生初始化函数。

| 项目             | 已观测结构            |
| -------------- | ---------------- |
| 架构             | AArch64          |
| 受保护映像          | Mach-O 映像        |
| 自定义可执行节        | `__objd`         |
| 初始化表           | `__init_offsets` |
| 虚拟化 wrapper 大小 | 12 字节            |
| 虚拟化 wrapper 数量 | 已分析布局中为 512 个    |
| 普通初始化函数数量      | 随映像变化            |

## 虚拟化初始化条目

每个 wrapper 将初始化条目编号传递给共享 dispatcher。Dispatcher 保存虚拟化函数所需的参数和栈帧状态，然后将控制权交给 VM。在已观测布局中，wrapper 编号连续，虚拟化条目之后为普通原生初始化函数。

虚拟化条目同时包含保护机制初始化和原有初始化逻辑。已分析的构建使用相同的 wrapper 数量和重复出现的 helper 模板，但在 Mach-O 映像中的位置不同。

## 格式覆盖范围

目前的格式覆盖范围仅限于 AArch64 IL2CPP 构建。

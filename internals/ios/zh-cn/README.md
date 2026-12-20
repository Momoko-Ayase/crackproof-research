---
description: "Mach-O 保护结构、虚拟化初始化、IL2CPP 元数据及运行时终止机制。"
icon: apple-whole
---

# CrackProof for iOS 内部机制

CrackProof for iOS 将保护代码嵌入 ARM64 Mach-O 映像。该格式由三部分组成：自定义可执行节中的虚拟化初始化代码、加密的 IL2CPP 元数据和方法令牌打乱机制，以及可能触发进程终止的运行时检查。

Mach-O 初始化表同时保留虚拟化初始化条目和普通原生初始化函数。保护运行时会在 IL2CPP 读取元数据前将其恢复到内存中。

## 章节

<table data-view="cards"><thead><tr><th width="48"></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><i class="fa-folder-tree"></i></td><td><strong>文件格式</strong></td><td>Mach-O 映像布局、自定义可执行节及虚拟化初始化条目。</td><td><a href="file-format/file-format.md">文件格式</a></td></tr><tr><td><i class="fa-play"></i></td><td><strong>运行时</strong></td><td>虚拟化初始化、保护工作线程及进程终止路径。</td><td><a href="runtime/runtime.md">运行时</a></td></tr><tr><td><i class="fa-database"></i></td><td><strong>元数据</strong></td><td>外部加密的 IL2CPP 元数据及方法令牌打乱机制。</td><td><a href="metadata/metadata.md">元数据</a></td></tr><tr><td><i class="fa-compass"></i></td><td><strong>分析</strong></td><td>结构验证、运行时观测依据及待确认的保护机制。</td><td><a href="analysis/analysis.md">分析</a></td></tr></tbody></table>

## 与 Android SO 的关系

CrackProof 的 Android 和 iOS 版本都在加载时执行保护代码，并保护 IL2CPP 元数据。Android 在 ELF64 库中使用嵌套的加载器数据流；iOS 则在 Mach-O 映像中嵌入虚拟化初始化条目。Android 的元数据机制参见 [Android SO 元数据概览](https://app.gitbook.com/s/Aoyn9wKiHAVzBKGSUifa/metadata/metadata)。

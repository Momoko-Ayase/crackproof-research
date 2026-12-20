---
description: "结构验证、运行时观测依据及待确认的保护机制。"
icon: compass
---

# 分析

Mach-O 节和初始化表可用于识别虚拟化布局。元数据结构检查验证恢复后的方法令牌范围；运行时跟踪用于区分常规进程退出与执行状态破坏导致的崩溃。

## 分析内容

<table data-view="cards"><thead><tr><th width="48"></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><i class="fa-list-check"></i></td><td><strong>验证清单</strong></td><td>Mach-O、IL2CPP 元数据及运行时观测的结构检查项。</td><td><a href="validation.md">验证清单</a></td></tr></tbody></table>

目前的运行时观测覆盖初始化及之后的短时间运行。

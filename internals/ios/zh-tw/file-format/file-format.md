---
description: "Mach-O 映像配置、自訂可執行區段及虛擬化初始化項目。"
icon: folder-tree
---

# 檔案格式

## Mach-O 配置

受保護的 ARM64 Mach-O 配置包含自訂可執行區段 `__objd`，其中存放 VM、虛擬化初始化 wrapper、共用 dispatcher 和重複出現的執行階段 helper。初始化表 `__init_offsets` 同時參照虛擬化 wrapper 和一般原生初始化函式。

| 項目             | 已觀測結構            |
| -------------- | ---------------- |
| 架構             | AArch64          |
| 受保護映像          | Mach-O 映像        |
| 自訂可執行區段        | `__objd`         |
| 初始化表           | `__init_offsets` |
| 虛擬化 wrapper 大小 | 12 位元組           |
| 虛擬化 wrapper 數量 | 已分析配置中為 512 個    |
| 一般初始化函式數量      | 隨映像變動            |

## 虛擬化初始化項目

每個 wrapper 將初始化項目的編號傳遞給共用 dispatcher。Dispatcher 儲存虛擬化函式所需的引數及堆疊框架狀態，接著將控制權交給 VM。在已觀測配置中，wrapper 編號連續，虛擬化項目後為一般原生初始化函式。

虛擬化項目同時包含保護機制初始化和原有的初始化邏輯。已分析的建置版本使用相同的 wrapper 數量和重複出現的 helper 範本，但在 Mach-O 映像中的位置不同。

## 格式涵蓋範圍

目前的格式涵蓋範圍僅限於 AArch64 IL2CPP 建置版本。

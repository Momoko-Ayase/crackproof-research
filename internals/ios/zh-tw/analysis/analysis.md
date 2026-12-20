---
description: "結構驗證、執行階段觀測依據及待確認的保護機制。"
icon: compass
---

# 分析

Mach-O 區段和初始化表可用於辨識虛擬化配置。中繼資料結構檢查驗證復原後的方法 token 範圍；執行階段追蹤用於區分一般程序結束與執行狀態破壞造成的當機。

## 分析內容

<table data-view="cards"><thead><tr><th width="48"></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><i class="fa-list-check"></i></td><td><strong>驗證清單</strong></td><td>Mach-O、IL2CPP 中繼資料及執行階段觀測的結構檢查項目。</td><td><a href="validation.md">驗證清單</a></td></tr></tbody></table>

目前的執行階段觀測涵蓋初始化及之後的短時間執行。

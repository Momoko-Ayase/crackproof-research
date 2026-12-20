---
description: "外部加密的 IL2CPP 中繼資料及方法 token 擾亂機制。"
icon: database
---

# 中繼資料

## 儲存配置

在已分析的 iOS 配置中，受保護的 Mach-O 映像與加密的外部 `global-metadata.dat` 搭配使用。保護執行階段會在 IL2CPP 讀取中繼資料前，將其復原至記憶體中。

## 方法 token

CrackProof 使用隨建置版本變動的參數擾亂方法 token。在復原後的明文中繼資料中，各 IL2CPP image 的方法 token 構成連續的有效範圍，符合 IL2CPP 按 image 索引方法的機制。

## 與 Android 的關係

Android SO 依版本使用方法 token 或 `methodIndex` 置換，也存在外部及內嵌中繼資料儲存形式。參見 [Android SO 中繼資料概覽](https://app.gitbook.com/s/HezwIJwx0lhm5CUG7g8R/metadata/metadata)。

iOS 配置與 Android 的外部中繼資料形式類似。待確認的問題包括：token 置換是否相同、iOS 支援哪些中繼資料版本，以及是否存在內嵌儲存形式。

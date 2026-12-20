---
description: "暗号化された外部 IL2CPP メタデータとメソッドトークンの攪乱。"
icon: database
---

# メタデータ

## 格納形式

解析済みの iOS 配置では、保護された Mach-O イメージが暗号化された外部 `global-metadata.dat` と組み合わせて使用される。ランタイムは IL2CPP がメタデータを読み取る前にメモリ上で復元する。

## メソッドトークン

CrackProof はビルドごとのパラメーターを使用してメソッドトークンを攪乱する。復元された平文メタデータでは、各 IL2CPP image のメソッドトークンが連続した有効範囲をなし、IL2CPP の image 単位のメソッドインデックスと整合する。

## Android との関係

Android SO はバージョンに応じたメソッドトークンまたは `methodIndex` の置換を用い、外部または埋め込み形式でメタデータを格納する。[Android SO メタデータの概要](https://app.gitbook.com/s/Uiv7ZqRm9GbUFbENk158/metadata/metadata) を参照。

iOS の配置は Android の外部メタデータ形式に似ている。未解決の問題には、トークン置換が同一かどうか、iOS でどのメタデータバージョンがサポートされるか、埋め込み格納形式が存在するかが含まれる。

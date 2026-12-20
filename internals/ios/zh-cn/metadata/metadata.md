---
description: "外部加密的 IL2CPP 元数据及方法令牌打乱机制。"
icon: database
---

# 元数据

## 存储布局

在已分析的 iOS 布局中，受保护的 Mach-O 映像与加密的外部 `global-metadata.dat` 配套使用。保护运行时会在 IL2CPP 读取元数据前，将其恢复到内存中。

## 方法令牌

CrackProof 使用随构建变化的参数打乱方法令牌。在恢复后的明文元数据中，各 IL2CPP image 的方法令牌构成连续的有效范围，符合 IL2CPP 按 image 索引方法的机制。

## 与 Android 的关系

Android SO 根据版本使用方法令牌或 `methodIndex` 置换，并存在外部和嵌入式元数据存储形式。参见 [Android SO 元数据概览](https://app.gitbook.com/s/Aoyn9wKiHAVzBKGSUifa/metadata/metadata)。

iOS 布局与 Android 的外部元数据形式类似。待确认的问题包括：令牌置换是否相同、iOS 支持哪些元数据版本，以及是否存在嵌入式存储形式。

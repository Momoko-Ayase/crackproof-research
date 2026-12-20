---
description: "Mach-O 保護結構、虛擬化初始化、IL2CPP 中繼資料及執行階段終止機制。"
icon: apple-whole
---

# CrackProof for iOS 內部機制

CrackProof for iOS 將保護程式碼嵌入 ARM64 Mach-O 映像。該格式由三部分組成：自訂可執行區段中的虛擬化初始化程式碼、加密的 IL2CPP 中繼資料和方法 token 擾亂機制，以及可能觸發程序終止的執行階段檢查。

Mach-O 初始化表同時保留虛擬化初始化項目和一般原生初始化函式。保護執行階段會在 IL2CPP 讀取中繼資料前，將其復原至記憶體中。

## 章節

<table data-view="cards"><thead><tr><th width="48"></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><i class="fa-folder-tree"></i></td><td><strong>檔案格式</strong></td><td>Mach-O 映像配置、自訂可執行區段及虛擬化初始化項目。</td><td><a href="file-format/file-format.md">檔案格式</a></td></tr><tr><td><i class="fa-play"></i></td><td><strong>執行階段</strong></td><td>虛擬化初始化、保護工作執行緒及程序終止路徑。</td><td><a href="runtime/runtime.md">執行階段</a></td></tr><tr><td><i class="fa-database"></i></td><td><strong>中繼資料</strong></td><td>外部加密的 IL2CPP 中繼資料及方法 token 擾亂機制。</td><td><a href="metadata/metadata.md">中繼資料</a></td></tr><tr><td><i class="fa-compass"></i></td><td><strong>分析</strong></td><td>結構驗證、執行階段觀測依據及待確認的保護機制。</td><td><a href="analysis/analysis.md">分析</a></td></tr></tbody></table>

## 與 Android SO 的關係

CrackProof 的 Android 和 iOS 版本都在載入時執行保護程式碼，並保護 IL2CPP 中繼資料。Android 在 ELF64 函式庫中使用巢狀載入器資料流；iOS 則在 Mach-O 映像中嵌入虛擬化初始化項目。Android 的中繼資料機制參見 [Android SO 中繼資料概覽](https://app.gitbook.com/s/HezwIJwx0lhm5CUG7g8R/metadata/metadata)。

---
description: "Mach-O の保護構造、仮想化初期化、IL2CPP メタデータ、実行時の終了機構。"
icon: apple-whole
---

# CrackProof for iOS の内部構造

CrackProof for iOS は ARM64 Mach-O イメージに保護コードを組み込む。この形式は、独自の実行可能セクション内の仮想化初期化コード、暗号化された IL2CPP メタデータとメソッドトークンの攪乱、プロセス終了を引き起こす可能性がある実行時チェックで構成される。

Mach-O の初期化テーブルには、仮想化エントリと通常のネイティブ初期化関数の両方のエントリが残る。ランタイムは IL2CPP がメタデータを読み取る前にメモリ上で復元する。

## セクション

<table data-view="cards"><thead><tr><th width="48"></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><i class="fa-folder-tree"></i></td><td><strong>ファイル形式</strong></td><td>Mach-O の配置、独自の実行可能セクション、仮想化初期化エントリ。</td><td><a href="file-format/file-format.md">ファイル形式</a></td></tr><tr><td><i class="fa-play"></i></td><td><strong>ランタイム</strong></td><td>仮想化初期化、保護ワーカースレッド、プロセス終了経路。</td><td><a href="runtime/runtime.md">ランタイム</a></td></tr><tr><td><i class="fa-database"></i></td><td><strong>メタデータ</strong></td><td>暗号化された外部 IL2CPP メタデータとメソッドトークンの攪乱。</td><td><a href="metadata/metadata.md">メタデータ</a></td></tr><tr><td><i class="fa-compass"></i></td><td><strong>解析</strong></td><td>構造検証、実行時の観測根拠、未解明の保護機構。</td><td><a href="analysis/analysis.md">解析</a></td></tr></tbody></table>

## Android SO との関係

CrackProof の Android 版と iOS 版はどちらもロード時に保護コードを実行し、IL2CPP メタデータを保護する。Android は ELF64 ライブラリ内で入れ子になったローダーストリームを使用し、iOS は Mach-O イメージに仮想化初期化エントリを組み込む。Android のメタデータ機構については [Android SO メタデータの概要](https://app.gitbook.com/s/Uiv7ZqRm9GbUFbENk158/metadata/metadata) を参照。

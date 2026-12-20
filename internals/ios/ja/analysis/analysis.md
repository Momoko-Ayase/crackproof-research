---
description: "構造検証、実行時の観測根拠、未解明の保護機構。"
icon: compass
---

# 解析

Mach-O のセクションと初期化テーブルから仮想化配置を識別できる。メタデータ構造の検証では復元後のメソッドトークン範囲を確認し、実行時のトレースでは通常のプロセス終了と実行状態の破壊によるクラッシュを区別する。

## 解析項目

<table data-view="cards"><thead><tr><th width="48"></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><i class="fa-list-check"></i></td><td><strong>検証チェックリスト</strong></td><td>Mach-O、IL2CPP メタデータおよび実行時観測の構造検証項目。</td><td><a href="validation.md">検証チェックリスト</a></td></tr></tbody></table>

現在の実行時観測は、初期化およびその直後の短時間を対象とする。

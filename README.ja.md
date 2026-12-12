# harness-cardbattle

[English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | 日本語

書籍『Harnessエンジニアリング：Codex AIゲーム開発入門』（xr-know-022）の連動リポジトリ——決算監査こそ対戦の Godot カードバトルゲームです。

| 項目 | 値 |
|---|---|
| 紐付け章 | ch11 カードバトル / ch15 戦略 AI 対戦相手（v2） |
| 技術スタック | GDScript（Godot 4.7、`version-lock.json` で固定）+ JSON カード契約 |
| 状態 | 実装済み（2026-11-19。11 スイート 610 checks 全グリーン。web-only 五点セットは jumper と同じ構成で 5311 にデプロイ済み） |

## プレイ方法

デッキ（aggro / control / midrange）を 1 つと、AI 対戦相手の戦略（アグレッシブ / 貪欲）を 1 つ選んで開始します。両ヒーローの初期ライフは 30。毎ターン手札を補充し、コストはターン経過とともに増えていきます。`data/cards/core_set.json` の契約カード（ダメージ / 回復 / シールド / 攻撃強化 / ドローの 5 種類の効果）を打って優位を積み上げ、ヒーローの攻撃時は現在の攻撃力で打ち合い、先に 0 になった側が負けです。グローバルな乱数ストリームはシード化されており、同じシード＋同じ操作なら必ず同じ対局になります。

## 特徴：決算監査こそ対戦

各カードを打った際の決算の一步一手（ドロー / 効果の解決 / ライフ減少 / 死亡 / ターン進行）はすべて対局台帳に記録されます。終局時に監査器がゼロから対局全体を独立リプレイして突き合わせ、台帳が一致しない場合（どの工程が改ざんされていても）その対局の成績は無効、監査は `ok=false` となります。**結果は突き合わせが通ったときだけ有効**であり、成績帳（`user://` のブラウザ側ストレージ）が受け入れるのは監査通過の勝局のみです。

## ローカルテスト

```bash
"D:/qiand-life/3-resources/8-ego/software/godot/Godot_v4.7-stable_win64_console.exe" --headless --path . --script res://tests/test_runner.gd
```

## デプロイ

web-only バリアント（tag push → Godot headless で静的成果物をエクスポート → nginx:alpine コンテナ）。五点セットは harness-jumper と同じ構成で、ポート 5311 / `https://hcardbattle.xiangru.uk`。詳細は `deploy/harness-cardbattle.sh` と `.github/workflows/ci.yml` を参照してください。

エンジニアリング規律は [CLAUDE.md](CLAUDE.md) を参照してください。

## 連動書籍と章対応マップ

> 同一ケースリポジトリを今後他の書籍でも利用する場合は、この節の下に書籍小節を追加してください。

### 書籍1『Harnessエンジニアリング：Codex AIゲーム開発入門』

- 書籍位置づけ：xr-know-022。第11・15・17章の本文コードブロックに本リポジトリの `source=` アンカーを付けています
- 対応バージョン：`v0.1.5-20261120`（registry凍結タグ。コードはこのタグを基準とします）

| 章 | 章題 | 対応ソースファイル |
| :--- | :--- | :--- |
| 11 | カードバトル | `scripts/menu_view.gd` + `scripts/battle_view.gd` + `scripts/core/battle.gd` + `scripts/core/cards.gd` + `scripts/core/effects.gd` + `scripts/core/ledger.gd` + `scripts/core/turn_machine.gd` + `scripts/core/rng.gd` + `scripts/result_view.gd` + `scripts/scorebook.gd` + `scripts/file_storage.gd` |
| 15 | 戦略 AI 対戦相手 | `scripts/menu_view.gd` + `scripts/core/opponent.gd` + `scripts/core/auditor.gd` + `scripts/result_view.gd` |
| 17 | 総合プロジェクト | `scripts/core/opponent.gd` + `scripts/core/auditor.gd` |

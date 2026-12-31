# Crumple Zone Architecture

ブラウザを信頼し、健全なWebアプリケーションを作るためのアーキテクチャ。「壊れ方」から設計を考える。

正しさとメンテナンス性が重要なWebアプリケーションを対象とする。MPA + Islands を基盤とする。

提供するもの:

* 不具合の低減 — クライアント状態を構造的に最小化する。状態が少なければ壊れる箇所も少ない
* 標準でセキュア — ルールに従って実装するだけで、セキュアな構成になる
* メンテナンス性 — フロントエンドは必要に応じて作り直せる薄さを保つ
* AIエージェント互換 — スキルがAIに一貫した実装基準を与える

原則:

リロードすれば正しい状態が再構築される。ユーザー体験をブラウザと一緒に作り込む。
設計原則の詳細は [architecture.md](architecture.md) を参照。

英語版: [../](../)

## ドキュメント

[skill/crz/skills/crz/](../skill/crz/skills/crz/SKILL.md) — Astro 実装スキル。`SKILL.md` にはすべてのタスクで必要なルールを置き、`references/` には特定の機能（キャッシュ、middleware、遷移後メッセージなど）の詳細を置く。各ファイルは `SKILL.md` が示す条件に当てはまるときに読まれる。開発時にディレクトリごとAIエージェントに渡す。

[skill/crz/skills/sieve/](../skill/crz/skills/sieve/SKILL.md) — CSS 実装スキル。crz のコンパニオン。構成は同じで、`SKILL.md` と、スタイリング方式ごと・手動ダークモード切替用の `references/` からなる。スタイリングを扱うタスクでは crz と併せて渡す。

[architecture.md](architecture.md) — スキルのルールの背景にある設計原則。AIが生成したコードのレビューや、判断に迷うケースで追加コンテキストとして使う。

[extensions.md](extensions.md) — MPA + Islands を超えるパターン: リアルタイム更新、キャッシュ層、楽観的な更新、セキュリティ上の考慮事項。

[references/api-maturity.md](references/api-maturity.md) — Baseline による採用規則が誤った答えを出すブラウザAPIと、その代替。architecture.md 5.4 から参照される。

[operations.md](operations.md) — AI駆動開発におけるCRZの展開方法: ドキュメントの役割、2エージェント分離、スキルプロンプトの作成。

## セットアップ

### Claude Code（プラグイン）

このリポジトリは Claude Code のプラグインマーケットプレイスである。追加したうえで、crz と sieve の両スキルを含む crz プラグインをインストールする:

```bash
claude plugin marketplace add koji-1009/crumple-zone-architecture
claude plugin install crz@crumple-zone-architecture
```

既定ではユーザースコープにインストールされる。`--scope project` または `--scope local` で変更できる。スキルは `/crz:crz` と `/crz:sieve` で呼び出す。

サードパーティのマーケットプレイスは自動更新が既定で無効である。`/plugin` → Marketplaces で有効にするか、手動で更新する:

```bash
claude plugin marketplace update crumple-zone-architecture
claude plugin update crz@crumple-zone-architecture
```

### Codex（プラグイン）

Codex も同じマーケットプレイスを読む。追加したうえで crz プラグインをインストールする:

```bash
codex plugin marketplace add koji-1009/crumple-zone-architecture
codex plugin add crz@crumple-zone-architecture
```

Claude Code と Codex では、タスクが frontmatter の description に合致すると自動でロードされる — crz は Astro 実装、sieve はスタイリングで。Claude Code では `/crz:crz` と `/crz:sieve` による明示的な呼び出しも引き続き使える — こちらが決定論的な経路である。コマンドの打ち忘れはサイレント故障だが、自動ロードがそれを回復に変える。各スキルは `skill/crz/skills/<name>/` の1ディレクトリで、Claude Code と Codex が共通で読む crz プラグインにまとめて配置している。`SKILL.md` はスキルの使用時にロードされ、`references/` 以下のファイルは `SKILL.md` が示す条件にタスクが当てはまったときにだけロードされる。

## 推奨するインテグレーション

[starbind](https://github.com/koji-1009/starbind) — コンポーネントの `<script>` に、`id` を持つ要素への型付き参照を提供する Astro インテグレーション。参照はテンプレートから生成されるため、markup を変更すると、合わなくなったスクリプトを TypeScript が報告する。同梱の `starbindpage()` は、ブラウザが何も知らせない `commandfor` / `popovertarget` の動かないボタンを報告し、`starbinddata()` は、テンプレートが書いた型と異なる型でスクリプトが読む JSON を報告する。crz が注意を促すことしかできなかった失敗が、ブラウザではなくビルドで表面化し、フォームの入力要素から導く表示は island にせず `<script>` のままにできる。crz スキルは starbind なしでも使える。導入済みのプロジェクトでは、スキルは [references/starbind.md](../skill/crz/skills/crz/references/starbind.md) に従う。

## License

MIT

# fm-tools

Apple純正のオンデバイス Foundation Models コマンド `fm` を使ったCLIツール集です。
処理はすべてMac上で完結するため、外部AIの無料枠・有料枠を消費しません。

こんな困りごと向けです。

1. 調べものをAIに要約させたいが、外部AIの無料枠を本作業のために温存したい
2. 長文を圧縮したいが、クラウドへ送らずに手元で完結させたい
3. `fm` の4,096トークンという文脈上限に、長い入力がそのまま入らない

## fm_search — Web検索＋オンデバイス要約

Webを検索し、fmの4,096トークン文脈に収まるダイジェストを作り、
出典URL付きで日本語回答させます。回答はダイジェストの範囲内のみから生成します。

```sh
python3 fm_search.py [--results N] <検索語...>
ruby fm_search.rb [--results N] <検索語...>
```

検索バックエンド（利用可能なものを上から採用）：

| 条件 | バックエンド |
|---|---|
| `TAVILY_API_KEY` 設定あり（例：`~/.zshenv`） | Tavily API |
| `BRAVE_API_KEY` 設定あり | Brave Search API |
| どちらもなし | DuckDuckGo HTML（キー不要、ベストエフォート） |

## fm_digest — 長文圧縮（map-reduce）

長文を `fm count-tokens` で実測しながら分割し、`fm respond` で部分要約して
再帰的に統合します。途中結果は `<入力ファイル>.fmwork/` にキャッシュされ、
中断しても続きから再開できます。

```sh
python3 fm_digest.py [--instruction "..."] [--out FILE] input.txt
```

## 対象・要件

- `fm` コマンド（`fm respond`／`fm count-tokens`）が使えるmacOS
- Python 3 または Ruby（標準ライブラリのみ、追加パッケージ不要）
- AIエージェント（Muse／Claude Code／Codex／OpenCode／Hermes Agent／ChatGPT／Gemini等）から
  外部枠を消費しない下処理として呼び出す用途にも使えます

全体のツール・スキル集は本体リポジトリ
[muse-claude-hermes-mac-tools](https://github.com/tadshino/muse-claude-hermes-mac-tools)
にあります。English: [README.en.md](README.en.md)

## ライセンス

MIT（LICENSE参照）

## セキュリティ注記

任意の検索APIキー（`TAVILY_API_KEY`／`BRAVE_API_KEY`）は環境変数から読み、
それぞれ Tavily／Brave の公式エンドポイントへ認証として送るだけです。
保存・記録・第三者送信はしません。キーなしでも DuckDuckGo 経路で動きます。

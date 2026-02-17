# beforeunload-test

ブラウザの `beforeunload` イベントおよびSPAにおけるナビゲーション防止の動作確認用テストページ集です。

## ファイル構成

| ファイル | 説明 |
|---------|------|
| `index.html` | 基本的な `beforeunload` イベントのテスト。フォーム送信ボタンをクリックしていない場合、ページ離脱時に確認ダイアログを表示 |
| `spa.html` | SPA での `beforeunload` テスト。History API による画面遷移と履歴の可視化 |
| `spa-navigate.html` | Navigation API の `navigate` イベントを使用したナビゲーション制御のテスト |
| `spa-popstate.html` | `popstate` イベントを使用したブラウザバック制御のテスト |

## 使い方

任意のローカルサーバーでホストして、各HTMLファイルをブラウザで開いてください。

```bash
# 例: Python
python -m http.server 8000

# 例: npx
npx serve
```

## 参考

- [beforeunloadイベントでページ離脱を検知する](https://qiita.com/shigakin/items/6da92995b8539879bfb7)

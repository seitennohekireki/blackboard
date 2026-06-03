# 黒板アプリ 🖊

Node.js 標準モジュールのみで動く軽量な黒板 Web アプリです。  
外部依存ゼロ・`npm install` 不要。

## 起動方法

```bash
node server.js
# → http://localhost:3000
```

ポートを変えたい場合：

```bash
PORT=8080 node server.js
```

## 機能

- チョーク風の描き味（テクスチャ付き）
- 7色のチョーク
- 消しゴム
- 太さ調整
- 全消し
- タッチ操作対応（スマホ・タブレット）

## 構成

```
blackboard-app/
├── server.js        # HTTP サーバー（標準モジュールのみ）
├── package.json
└── public/
    └── index.html   # 黒板アプリ本体
```

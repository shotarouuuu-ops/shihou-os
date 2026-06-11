# 司法予備試験 合格支援OS — セットアップガイド

## 構成ファイル一覧

| ファイル | 役割 |
|---|---|
| `index.html` | アプリ本体（これを GitHub Pages でホスト） |
| `manifest.json` | ホーム画面追加用の設定 |
| `sw.js` | オフライン対応（自動で働く） |
| `icon-192.png` / `icon-512.png` | ホーム画面アイコン |
| `worker.js` | Cloudflare にデプロイする API プロキシ |

---

## STEP 1 — GitHub リポジトリを作る

1. [github.com](https://github.com) でアカウント作成（無料）
2. 右上の「＋」→「New repository」
3. Repository name: `shihou-os`（なんでもよい）
4. **Public** を選択 → 「Create repository」
5. 「uploading an existing file」をクリック
6. このフォルダ内の全ファイルをドラッグ＆ドロップ
7. 「Commit changes」をクリック

---

## STEP 2 — GitHub Pages を有効にする

1. リポジトリの「Settings」タブ
2. 左メニュー「Pages」
3. Source: **Deploy from a branch**
4. Branch: **main** / **(root)** → 「Save」
5. 数分後に `https://あなたのユーザー名.github.io/shihou-os/` で公開される

---

## STEP 3 — Cloudflare Worker をデプロイする（AI機能に必要）

### 3-1. Cloudflare アカウント作成
[cloudflare.com](https://cloudflare.com) で無料アカウントを作成。

### 3-2. Worker を作る
1. ダッシュボード → 「Workers & Pages」→「Create」
2. 「Create Worker」→ 適当な名前（例: `shihou-proxy`）→「Deploy」
3. 「Edit code」をクリック
4. 表示されているコードを全部削除し、`worker.js` の中身をコピー＆ペースト
5. 「Deploy」をクリック

### 3-3. API キーを環境変数に設定
1. Worker の設定画面 →「Settings」→「Environment Variables」
2. 「Add variable」をクリック
3. Variable name: `ANTHROPIC_API_KEY`
4. Value: Anthropic の API キー（`sk-ant-...` から始まる文字列）
   → [console.anthropic.com](https://console.anthropic.com) で取得
5. 「Save」をクリック → Workerを再デプロイ（「Deployments」→「Deploy」）

### 3-4. Worker の URL をメモする
設定画面に表示される URL（例: `https://shihou-proxy.あなたの名前.workers.dev`）

---

## STEP 4 — アプリを開いてセットアップ

1. Safari で `https://あなたのユーザー名.github.io/shihou-os/` を開く
2. 初回設定画面が表示される
3. STEP 3-4 でメモした Worker の URL を貼り付け
4. 「テストして保存」→「✓ 接続成功！」と表示されれば完了

---

## STEP 5 — ホーム画面に追加する（iPhone / iPad）

1. Safari でアプリを開く
2. 下部の共有ボタン（□↑）をタップ
3. 「ホーム画面に追加」をタップ
4. 名前はそのままで「追加」
5. ホーム画面にアイコンが追加される

次回からはアイコンをタップするだけで起動。

---

## よくある質問

**Q: 学習データは端末に保存される？**
A: はい。localStorage に自動保存されます。端末をまたいで共有したい場合は、同じブラウザ（Safari）から同じ URL を開くことで利用できますが、データは端末ごとに独立しています。

**Q: AI機能なしで使える？**
A: はい。初回設定で「AIなしで使う」を選ぶと、短答演習・条文マスター・答案構成・学習ログは全機能使えます。AI教師・AI採点・AI無限演習のみ使えなくなります。

**Q: Cloudflare Worker の費用は？**
A: 無料プランで 1日100,000リクエストまで無料。個人利用では十分すぎる上限です。

**Q: Anthropic API の費用は？**
A: 従量課金。Claude Sonnet 4 は入力 3ドル/100万トークン・出力 15ドル/100万トークン。1回の質問は平均 500〜1000トークン程度なので、1日10回使っても月数十円程度です。

**Q: 妻（別の人）が使う場合は？**
A: 同じ Worker URL を共有してもよいし、別の Worker を作ってもよいです。学習データは各端末のブラウザに独立して保存されるため、干渉しません。

---

## 注意事項

- 本アプリの条文・判例解説は学習用の要約です。正確な原文は [e-Gov 法令検索](https://elaws.e-gov.go.jp) で確認してください。
- AI が生成した問題・解説に誤りが含まれる場合があります。疑問点は原典で確認してください。
- API キーは絶対に他人に教えないでください。Cloudflare の環境変数に設定する限り、端末には保存されません。

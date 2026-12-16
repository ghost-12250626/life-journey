# Life Journey
日本語の個人用バケットリストPWA。外部API、広告、サーバーDBなし。

## 配置
GitHub Pages で main / (root) を選択。HTTPSで初回アクセスしてサービスワーカーが登録された後、オフライン利用可能。

## データ
IndexedDBの life-journey / state / main に version:1 のJSON互換オブジェクトを保存。goals, categories, theme を含む。写真は縮小JPEGのdata URLとして保存。バックアップはJSONでエクスポートできる。個人データをリポジトリにアップロードしない。ブラウザの保存領域消去に備えて定期バックアップが必要。

## 将来のiOSアプリ化
HTML/CSS/JavaScriptをCapacitorなどのWebViewベースのアプリで再利用し、バックアップJSONを復元する。ネイティブ側のファイル選択・保存や署名、実機テストは別途必要。保存領域はWeb版と異なるため自動移行されない。

## 初版の確認項目
登録、編集、達成取消、検索、並び替え、カテゴリ、写真、バックアップと復元、テーマ、オフライン、Safariホーム画面追加。実機で確認するまで動作保証はしない。

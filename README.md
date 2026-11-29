# MLTG Web Application 🎁

**MetagriLabo Thanks Gift (MLTG) NFT交換プラットフォーム**

NFTを実物商品と交換できるWeb3アプリケーション。ユーザーは保有するNFTを選択し、配送情報を入力することで、農産物やオリジナルTシャツなどの物理的な商品と交換できます。

[![React](https://img.shields.io/badge/React-18.2.0-blue.svg)](https://reactjs.org/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

---

## 📋 目次

- [主要機能](#主要機能)
- [技術スタック](#技術スタック)
- [セットアップ](#セットアップ)
- [開発](#開発)
- [環境変数](#環境変数)
- [使用方法](#使用方法)
- [デプロイ](#デプロイ)
- [トラブルシューティング](#トラブルシューティング)
- [ドキュメント](#ドキュメント)
- [貢献](#貢献)
- [ライセンス](#ライセンス)

---

## ✨ 主要機能

### 🔐 ウォレット接続
- **MetaMask統合** - 安全なウォレット接続
- **WalletConnect対応** - Reown Project IDを使用したモバイルウォレット接続
- **マルチチェーン** - Polygon, Ethereum, Base等に対応

### 🖼️ NFT管理
- **保有NFT一覧表示** - 所有するMLTG NFTを自動表示
- **IPFS画像表示** - 分散型ストレージから画像を取得
- **リアルタイム更新** - アカウント・ネットワーク変更を自動検知

### 📦 商品交換システム
- **配送情報入力** - 名前、住所、電話番号、メールアドレス
- **サイズ選択** - Tシャツ交換時のサイズ指定（S/M/L/XL/その他）
- **イベントチケット専用フォーム** - 名前・メールアドレス・PeatixセミナーURL・セミナー名を入力
- **NFT種別による自動フォーム切り替え** - Key IDに基づき適切なフォームを表示
- **NFT自動転送** - 交換時に管理者ウォレットへ自動転送
- **注文データ管理** - Airtableで注文情報を一元管理

### 🎨 ユーザー体験
- **リアルタイムバリデーション** ⭐NEW
  - 名前、郵便番号、メール、電話番号の自動検証
  - エラーメッセージの即座表示
- **エラー通知システム** ⭐NEW
  - 分かりやすいエラーメッセージ
  - トランザクション失敗時の詳細説明
- **ローディングインジケーター** ⭐NEW
  - NFT読み込み中のスピナー表示
- **Polygon自動切り替え** ⭐NEW
  - ワンクリックでPolygonネットワークに切り替え

---

## 🛠️ 技術スタック

### フロントエンド
- **React** 18.2.0 - UIフレームワーク
- **React Bootstrap** 2.5.0 - UIコンポーネント
- **React Router DOM** 6.4.2 - ルーティング

### Web3
- **ThirdWeb SDK** 3.10.67 - スマートコントラクト操作
- **ethers.js** 5.7.2 - Ethereum相互作用
- **WalletConnect** 1.8.0 - モバイルウォレット接続

### 外部サービス
- **Alchemy NFT API** - 保有NFT・メタデータ取得（2026-11 Moralisから切り替え）
- **Airtable API** - 注文データ保存
- **IPFS** - NFT画像ホスティング
- **Firebase Hosting** - Webホスティング

### 開発ツール
- **Create React App** 5.0.1 - 開発環境
- **CRACO** 7.1.0 - Webpack設定拡張

---

## 🚀 セットアップ

### 必要要件

- Node.js 16.x 以上
- npm 8.x 以上
- MetaMask ブラウザ拡張機能
- Alchemy API Key（Polygon Mainnet を有効化したApp）
- Airtable Personal Access Token
- ThirdWeb Client ID
- Reown Project ID（WalletConnect）

### インストール

```bash
# リポジトリのクローン
git clone https://github.com/NouJouJin/MLTGwebAppTest.git
cd MLTGwebAppTest

# 依存関係のインストール
npm install

# 環境変数の設定
cp .env.example .env
# .env ファイルを編集してAPI Keyを設定
```

### 環境変数の設定

`.env.local` ファイルをローカル開発用に作成し、Vercelでは管理画面で環境変数を設定します。

**サーバーサイド環境変数**（Vercel管理画面で設定）:
```bash
ALCHEMY_API_KEY=your_alchemy_api_key
AIRTABLE_API_KEY=your_airtable_api_key
AIRTABLE_BASE_ID=your_base_id
AIRTABLE_NFT_TABLE_ID=your_nft_table_id
AIRTABLE_ORDERS_TABLE_ID=your_orders_table_id
NFT_CONTRACT_ADDRESS=0xe828376750fa25a27d67ba7f5e9908ed85f9738b
NFT_CONTRACT_ADDRESS_2027=0x5ecbE52F8c34888e54393b3A83cc7a838Fe0D417
```

**クライアントサイド環境変数**:
```bash
REACT_APP_THIRDWEB_CLIENT_ID=your_thirdweb_client_id
REACT_APP_WALLETCONNECT_PROJECT_ID=your_walletconnect_project_id
```

thirdwebのClient IDは、thirdwebダッシュボードの **Allowed Domains** に利用ドメイン（本番・Preview・`localhost:3000`）を登録しないとRPCが401になります。

WalletConnectのProject IDは [Reown Dashboard](https://dashboard.reown.com/) で発行します。Reown側のAllowlistには、本番ドメインと使用するVercel Previewドメインを登録してください。

> **セキュリティ**: APIキーはサーバーサイドのみで使用され、ブラウザには露出しません。`REACT_APP_` で始まる値はブラウザへ公開されるため、秘密情報を設定しないでください。

詳細なセットアップ手順は [SETUP_GUIDE.md](SETUP_GUIDE.md) を参照してください。

---

## 💻 開発

### 開発サーバーの起動

```bash
npm start
```

ブラウザで `http://localhost:3000` を開きます。

### ビルド

```bash
npm run build
```

最適化されたプロダクションビルドが `build/` フォルダに生成されます。

### テスト

```bash
npm test
```

### コードフォーマット

```bash
# ESLintチェック（推奨設定）
npm run lint

# 自動修正
npm run lint:fix
```

---

## 🔐 環境変数

### 必須環境変数

| 変数名 | 説明 | 取得方法 |
|--------|------|---------|
| `ALCHEMY_API_KEY` | NFTデータ取得用API Key（サーバーサイド） | [Alchemy Dashboard](https://dashboard.alchemy.com/) でApp作成 |
| `REACT_APP_THIRDWEB_CLIENT_ID` | スマートコントラクト操作用Client ID | [ThirdWeb](https://thirdweb.com/) でアカウント作成 |
| `REACT_APP_WALLETCONNECT_PROJECT_ID` | スマホ・QRウォレット接続用Project ID | [Reown Dashboard](https://dashboard.reown.com/) でプロジェクト作成 |
| `AIRTABLE_API_KEY` | 注文データ保存用API Key（サーバーサイド） | [Airtable](https://airtable.com/create/tokens) でトークン作成 |

### セキュリティ重要事項

⚠️ **重要**:
- `.env` ファイルは **絶対にGitにコミットしないこと**
- API Keyを公開リポジトリに含めないこと
- 本番環境では別のAPI Keyを使用すること

---

## 📖 使用方法

### 1. ウォレット接続

1. ページ上部の「ウォレットに接続」ボタンをクリック
2. 接続するウォレットを選択
3. デスクトップではMetaMask拡張機能、スマホではMetaMaskアプリまたはWalletConnectで接続を承認

### POLが不足している場合

ページ上部の「POLの送付を申請する」を開き、Discord名と引き換えに使うPolygonウォレットの公開アドレスを入力してください。運営が内容を確認し、約0.1 POLを手動送付します。[申請フォームを別タブで開く](https://airtable.com/appq0R9tJ2BkvKhRt/pagqiVaYGOba7X8o1/form)。

### 2. NFT確認

- 接続後、自動的に保有するMLTG NFTが表示されます
- NFTが表示されない場合は、「Polygonネットワークに切り替える」ボタンをクリック

### 3. 商品交換

1. 交換したいNFTの「引き換え」ラジオボタンを選択
2. NFTの種別に応じたフォームが自動表示されます

   **通常NFT（農産物等）**
   - **名前**: 2文字以上
   - **郵便番号**: `123-4567` 形式
   - **住所**: 都道府県から番地まで
   - **電話番号**: `090-1234-5678` 形式
   - **メールアドレス**: 有効なメール形式
   - **備考**: 任意

   **オリジナルTシャツNFT**
   - 上記に加えて**サイズ**選択（S/M/L/XL/その他）

   **イベントチケットNFT**（Key ID: `recSuNlEXiAhHWJFA`）
   - **名前**: 2文字以上
   - **メールアドレス**: 有効なメール形式
   - **見たい過去のPeatixのセミナーURL**
   - **セミナー名**

3. 「申し込む」ボタンをクリック
4. 入力内容を確認
5. MetaMaskでトランザクションを承認
6. 完了メッセージを確認

---

## 🌐 デプロイ

### 環境変数の設定（本番環境）

Vercelの対象プロジェクトで `Settings` → `Environment Variables` を開き、次の値をProductionに設定します。Preview環境でも確認する場合はPreviewにも設定してください。

```bash
REACT_APP_WALLETCONNECT_PROJECT_ID=your_walletconnect_project_id
```

環境変数はビルド時に埋め込まれるため、追加・変更後は必ず再デプロイしてください。また、[Reown Dashboard](https://dashboard.reown.com/) のAllowlistには、実際に利用する本番・Previewドメインを登録します。

詳細は [SPECIFICATION.md](SPECIFICATION.md#デプロイメント) を参照。

---

## 🐛 トラブルシューティング

### NFTが表示されない

**症状**: ウォレット接続後もNFT一覧が空

**解決方法**:
1. Polygonネットワークに接続されているか確認
2. 「Polygonネットワークに切り替える」ボタンをクリック
3. ページをリロード

### 「NFT情報の取得に失敗しました」と表示される

**症状**: コンソールに `/api/moralis-nfts ... 401` または `502`

**解決方法**:
1. Vercelに `ALCHEMY_API_KEY` が設定されているか確認
2. 設定後に再デプロイしたか確認（ビルド開始後に追加した値は反映されない）
3. thirdwebのRPCも401なら、thirdwebの Allowed Domains にドメインがあるか確認

### 環境変数が読み込まれない

**症状**: `undefined` エラーが発生

**解決方法**:
```bash
# 開発サーバーを再起動
# Ctrl+C で停止
npm start
```

### トランザクションが失敗する

**症状**: "NFTの転送に失敗しました"

**解決方法**:
1. ウォレットにPOL（ガス代）があるか確認。不足時はページ上部のPOL送付申請を利用
2. ネットワークがPolygon Mainnetか確認
3. NFTの所有権を確認

その他の問題は [SPECIFICATION.md](SPECIFICATION.md#トラブルシューティング) を参照。

---

## 📚 ドキュメント

- **[SPECIFICATION.md](SPECIFICATION.md)** - 詳細技術仕様書
- **[SETUP_GUIDE.md](SETUP_GUIDE.md)** - セットアップガイド
- **[API_REFERENCE.md](API_REFERENCE.md)** - API仕様書
- **[.env.example](.env.example)** - 環境変数テンプレート

---

## 🏗️ プロジェクト構造

```
MLTGwebAppTest/
├── .env                    # 環境変数（Gitに含めない）
├── .env.example            # 環境変数テンプレート
├── .gitignore              # Git除外ファイル
├── package.json            # プロジェクト設定
├── craco.config.js         # Webpack設定
├── firebase.json           # Firebase設定
├── README.md               # このファイル
├── SPECIFICATION.md        # 技術仕様書
├── SETUP_GUIDE.md          # セットアップガイド
├── API_REFERENCE.md        # API仕様書
├── public/                 # 静的ファイル
│   ├── index.html          # HTMLテンプレート
│   └── ...
└── src/                    # ソースコード
    ├── App.js              # メインコンポーネント
    ├── App.css             # スタイル
    ├── index.js            # エントリーポイント
    └── images/             # 画像資産
```

---

## 🤝 貢献

プロジェクトへの貢献を歓迎します！

### 貢献方法

1. このリポジトリをフォーク
2. フィーチャーブランチを作成 (`git checkout -b feature/amazing-feature`)
3. 変更をコミット (`git commit -m '機能追加: 素晴らしい機能'`)
4. ブランチにプッシュ (`git push origin feature/amazing-feature`)
5. プルリクエストを作成

### コーディング規約

- ESLintの設定に従う
- コミットメッセージは日本語で明確に
- テストを追加（該当する場合）
- ドキュメントを更新

詳細は [SPECIFICATION.md](SPECIFICATION.md#開発ガイドライン) を参照。

---

## 🔒 セキュリティ

セキュリティ上の問題を発見した場合は、公開Issueではなく、直接プロジェクトメンテナーに連絡してください。

### セキュリティベストプラクティス

- API Keyを公開しない
- ユーザーの秘密鍵を保存しない
- トランザクション内容を明確に表示
- 入力値を常にバリデーション

詳細は [SPECIFICATION.md](SPECIFICATION.md#セキュリティ) を参照。

---

## 📝 変更履歴

### v1.4.0 (2026-11-29)

- POL不足時の申請フォームをサイト上部に埋め込み、Discord名とウォレットアドレスの受付を開始。
- 運営が申請を確認して約0.1 POLを手動送付する案内と、ガス不足エラーからの申請案内を追加。

### v1.3.0 (2026-11-11)

#### 修正（障害対応）
- 🐛 引換サイトで「NFT情報の取得に失敗しました」となる不具合を解消
  - 原因①: Moralisの無料枠が2026-09-01で終了し、NFT取得APIが401
  - 原因②: thirdwebの Allowed Domains が `embed.ipfscdn.io` のみで、本番ドメインからのRPCが401

#### 変更
- 🔄 NFT取得をMoralisからAlchemy NFT API v3へ切り替え（PR #9）。`/api/moralis-nfts` の名前とレスポンス形式は互換のまま
- 🔄 2026コントラクトのメタデータ補完RPCをAlchemy（Polygon）優先に変更
- 🔒 thirdwebの Allowed Domains に `mltg-farm.metagri-labo.com`・`mlt-gweb-app2025new.vercel.app`・`localhost:3000` を追加
- 📚 環境変数（`ALCHEMY_API_KEY`）・API仕様・トラブルシューティングを更新

---

### v1.2.0 (2026-04-02)

#### 追加
- ✨ イベントチケットNFT専用の引き換えフォーム（名前・メール・PeatixセミナーURL・セミナー名）
- ✨ NFT Key IDによるフォーム自動切り替え（通常 / Tシャツ / イベントチケット）

#### 変更
- 🔄 NFTコントラクトアドレスを `0x30961b851A8A766014E53955694b3210718066e5` に更新
- 🔒 `airtable-orders` APIの郵便番号・電話番号バリデーションをイベントチケット申請時は任意に変更

---

### v1.1.0 (2025-10-30)

#### 追加
- ✨ フォームバリデーション機能
- ✨ エラー通知システム
- ✨ Polygon自動切り替え機能
- ✨ ローディングインジケーター
- 📚 詳細な技術仕様書

#### 改善
- 🔒 API Keyを環境変数に移行
- 🎨 エラーハンドリングの強化
- 🐛 NFT読み込みの並列化

#### 修正
- 🐛 不要なCDNスクリプトを削除
- 🔒 .gitignoreに.envを追加

### v1.0.0 (2025-01-03)

- 🎉 初回リリース

---

## 📄 ライセンス

このプロジェクトはMITライセンスの下で公開されています。詳細は [LICENSE](LICENSE) ファイルを参照してください。

---

## 👥 クレジット

- **開発**: Studymeter Inc.
- **デザイン**: MetagriLabo
- **Web3統合**: ThirdWeb
- **NFTデータ**: Alchemy（2026-11まではMoralis）
- **データベース**: Airtable

---

## 📞 サポート

質問や問題がある場合：

- 📖 [ドキュメント](SPECIFICATION.md)を確認
- 🐛 [Issue](https://github.com/NouJouJin/MLTGwebAppTest/issues)を作成
- 💬 プロジェクトメンテナーに連絡

---

## 🌟 謝辞

このプロジェクトは以下のオープンソースプロジェクトを使用しています：

- [React](https://reactjs.org/)
- [ThirdWeb](https://thirdweb.com/)
- [ethers.js](https://docs.ethers.io/)
- [Bootstrap](https://getbootstrap.com/)
- [Create React App](https://create-react-app.dev/)

すべての貢献者とメンテナーに感謝します！

---

**Made with ❤️ by MetagriLabo Team**

# MLTG Web Application - 技術仕様書

**バージョン**: 1.4.0
**最終更新日**: 2026年11月29日
**プロジェクト**: MetagriLabo Thanks Gift (MLTG) NFT交換プラットフォーム

---

## 目次

1. [システム概要](#システム概要)
2. [アーキテクチャ](#アーキテクチャ)
3. [技術スタック](#技術スタック)
4. [機能仕様](#機能仕様)
5. [データフロー](#データフロー)
6. [セキュリティ](#セキュリティ)
7. [API仕様](#api仕様)
8. [フォームバリデーション](#フォームバリデーション)
9. [エラーハンドリング](#エラーハンドリング)
10. [状態管理](#状態管理)
11. [開発ガイドライン](#開発ガイドライン)
12. [デプロイメント](#デプロイメント)

---

## システム概要

### プロジェクト目的

MetagriLabo Thanks Gift (MLTG) は、NFTを実物商品と交換できるWeb3プラットフォームです。ユーザーは保有するNFTを選択し、配送情報を入力することで、対応する物理的な商品（農産物、オリジナルTシャツなど）と交換できます。

### 主要機能

1. **ウォレット接続**
   - MetaMask統合
   - WalletConnect対応
   - マルチチェーン対応（Polygon, Ethereum, Base等）

2. **NFT管理**
   - 保有NFT一覧表示
   - NFTメタデータの取得・表示
   - IPFS画像のレンダリング

3. **商品交換システム**
   - フォームベースの配送情報入力
   - Tシャツサイズ選択（特定NFT用）
   - NFT転送とデータベース記録

4. **ユーザー体験**
   - リアルタイムバリデーション
   - エラー通知システム
   - ローディングインジケーター
   - Polygon自動切り替え機能

---

### POL送付申請（2026-11-29追加）

- MLTG引き換えではPolygonのガス代としてPOLが必要。ページ上部の「POLの送付を申請する」から、ウォレット未接続でもフォームを展開できる。別タブで開くリンクも設置。
- Airtableフォームは [引き換え用POL送付申請](https://airtable.com/appq0R9tJ2BkvKhRt/pagqiVaYGOba7X8o1/form)。埋め込みには `https://airtable.com/embed/appq0R9tJ2BkvKhRt/pagqiVaYGOba7X8o1/form` を使用し、公開範囲はAnyone on the web。
- 必須入力はDiscord名とウォレットアドレス。アドレスは0xで始まる42文字と案内している。形式の自動検証は設定していない。
- 回答先はAirtableベース「MetagriLabo_Thanks_Gift（MLTG引き換え）」の [POL送付申請テーブル](https://airtable.com/appq0R9tJ2BkvKhRt/tblkzWe5h75t0VfcU/viwWl2VhhIeBmCeha)。運営が申請を確認し、対象ウォレットへ約0.1 POLを手動送付する。自動送金は行わない。
- 申請フォームはMLTTからMLTGへの交換に関する相談にも共用できる。MLTT交換サイト本体には今回組み込んでいない。独自MLTT交換システムのガスレス方式は別途その仕様を参照。
- 本番サイトで埋め込み表示、公開フォームの未ログイン表示と必須チェックを確認済み。テスト回答の保存と実送金は未確認。

---

## アーキテクチャ

### システムアーキテクチャ図

```
┌─────────────────┐
│   ユーザー      │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────┐
│   フロントエンド (React SPA)     │
│  ┌──────────────────────────┐  │
│  │  - MetaMask Integration  │  │
│  │  - ThirdWeb SDK          │  │
│  │  - Bootstrap UI          │  │
│  └──────────────────────────┘  │
└──────┬──────────────────┬───────┘
       │                  │
       ▼                  ▼
┌──────────────────────────────────┐
│  Vercel Serverless (/api)         │
│  - moralis-nfts / collection-nfts │
│  - airtable-nft-info / orders     │
└──────┬──────────────────┬────────┘
       ▼                  ▼
┌─────────────┐    ┌──────────────┐
│  Alchemy    │    │  Airtable    │
│  NFT API    │    │  Database    │
│  (NFT Data) │    │  (Orders)    │
└─────────────┘    └──────────────┘
       │
       ▼
┌─────────────────────────┐
│  Blockchain Network     │
│  - Polygon Mainnet      │
│  - Ethereum Mainnet     │
│  - Base                 │
└─────────────────────────┘
```

### コンポーネント構成

```
src/
├── App.js              # メインアプリケーションコンポーネント
│   ├── State Management
│   ├── Web3 Integration
│   ├── NFT Display
│   ├── Form Handling
│   └── Error Handling
├── App.css             # スタイル定義
├── index.js            # エントリーポイント
└── images/             # 静的画像資産
```

---

## 技術スタック

### フロントエンド

| カテゴリ | 技術 | バージョン | 用途 |
|---------|------|-----------|------|
| **フレームワーク** | React | 18.2.0 | UI構築 |
| **UIライブラリ** | React Bootstrap | 2.5.0 | コンポーネント |
| **ルーティング** | React Router DOM | 6.4.2 | SPA ルーティング |
| **Web3** | ThirdWeb SDK | 3.10.67 | スマートコントラクト操作 |
| **Web3** | ethers.js | 5.7.2 | Ethereum相互作用 |
| **ウォレット** | WalletConnect | 1.8.0 | モバイルウォレット接続 |
| **ビルドツール** | Create React App | 5.0.1 | 開発環境 |
| **ビルド拡張** | CRACO | 7.1.0 | Webpack設定 |

### 外部サービス

| サービス | 用途 | 認証方式 |
|---------|------|---------|
| **Alchemy NFT API** | 保有NFT・メタデータ取得（2026-11-11 Moralisから切り替え） | API Key（サーバーサイド） |
| **Alchemy RPC (Polygon)** | 2026コントラクトのオンチェーンメタデータ補完 | API Key（サーバーサイド） |
| **thirdweb** | ウォレット接続・RPC（Client ID） | Client ID＋許可ドメイン |
| **Airtable API** | 注文データ保存 | Personal Access Token |
| **IPFS** | NFT画像ホスティング | パブリック |
| **Firebase Hosting** | Webホスティング | なし |
| **Google Analytics** | アクセス解析 | トラッキングID |

### ブロックチェーン対応

| ネットワーク | Chain ID | 用途 |
|-------------|----------|------|
| Polygon Mainnet | 137 (0x89) | メイン運用 |
| Ethereum Mainnet | 1 (0x1) | サポート |
| Goerli Testnet | 5 (0x5) | テスト |
| Mumbai Testnet | 80001 (0x13881) | テスト |
| Base Mainnet | 8453 (0x2105) | サポート |
| Base Sepolia | 84532 (0x14980) | テスト |

---

## 機能仕様

### 1. ウォレット接続機能

#### MetaMask接続

**関数**: `getAccount()`

```javascript
// 機能: MetaMaskからアカウント情報を取得
// 戻り値: string（アドレス）または空文字列
// エラーハンドリング:
//   - 4001: ユーザーが接続を拒否
//   - その他: コンソールにエラー出力
```

**イベントリスナー**:
- `accountsChanged`: アカウント変更時
- `chainChanged`: ネットワーク変更時

#### スマホ・WalletConnect接続

- ThirdWebの `metamaskWallet()` と `walletConnect()` を接続候補として登録
- スマホの通常ブラウザからMetaMaskアプリへのディープリンクに対応
- WalletConnect v2の接続にはReown Dashboardで発行したProject IDを使用
- 接続時にPolygon Mainnetへの切り替えを要求

**外部設定**:

| 項目 | 設定 |
|------|------|
| Project ID発行元 | [Reown Dashboard](https://dashboard.reown.com/) |
| 環境変数 | `REACT_APP_WALLETCONNECT_PROJECT_ID` |
| Allowlist | 本番ドメインおよび使用するVercel Previewドメイン |

Project IDはクライアントへ公開される識別子であり、アクセス元の制限はReown側のAllowlistで行う。

#### Polygon自動切り替え

**関数**: `switchToPolygon()`

```javascript
// 機能: Polygon Mainnetへ自動切り替え
// プロセス:
//   1. wallet_switchEthereumChain を呼び出し
//   2. エラーコード 4902 の場合、wallet_addEthereumChain で追加
//   3. RPC URL、チェーン名、通貨情報を自動設定
```

**設定値**:
- Chain ID: `0x89`
- RPC URL: `https://polygon-rpc.com/`
- Currency: MATIC
- Block Explorer: `https://polygonscan.com/`

---

### 2. NFT表示機能

#### NFTデータ取得

**関数**: `handleAccountChanged()`

**フロー**:
```
1. アカウント情報取得
2. チェーンID取得
3. チェーン名変換
4. `/api/moralis-nfts` 経由でAlchemy NFT APIからNFT取得（特定コントラクトのみ）
5. 並列処理でAirtable情報取得
6. NFTリストをソート（発行日順）
7. State更新
```

**対象コントラクト**:
```
環境変数 `NFT_CONTRACT_ADDRESSES`（カンマ区切り）、または
`NFT_CONTRACT_ADDRESS` と `NFT_CONTRACT_ADDRESS_2027` で設定
```

**データ構造**:
```javascript
{
  contract_name: string,      // コントラクト名
  image: string,              // IPFS画像URL
  nft_name: string,           // NFT名
  present_detail: string,     // 交換可能商品
  token_address: string,      // コントラクトアドレス
  token_id: string,           // トークンID
  amount: number,             // 所有数量
  key_id: string              // Airtable Key ID
}
```

---

### 3. フォームバリデーション

#### バリデーションルール

**関数**: `validateForm(formData)`

| フィールド | ルール | エラーメッセージ |
|-----------|--------|----------------|
| **名前** | 2文字以上 | "名前は2文字以上で入力してください" |
| **郵便番号** | `^\d{3}-\d{4}$` | "郵便番号は「123-4567」の形式で入力してください" |
| **メールアドレス** | `^[^\s@]+@[^\s@]+\.[^\s@]+$` | "有効なメールアドレスを入力してください" |
| **電話番号** | `^0\d{1,4}-\d{1,4}-\d{4}$` | "電話番号は「000-0000-0000」の形式で入力してください" |

#### バリデーション実装

```javascript
// 入力値検証
const errors = validateForm(formData);

// エラーがある場合
if (Object.keys(errors).length > 0) {
  setFormErrors(errors);
  setError("入力内容にエラーがあります。修正してください。");
  return; // 送信を中断
}
```

---

### 4. 商品交換フロー

#### 標準フロー

```
1. ユーザーがNFTを選択
2. 配送情報フォームを表示
3. ユーザーが情報を入力
4. バリデーション実行
5. 確認ダイアログ表示
6. ユーザーが承認
7. NFT転送トランザクション
8. Airtableにデータ保存
9. 成功通知表示
10. フォームリセット
```

#### Tシャツ交換フロー（特定NFT）

**対象Key ID**:
```javascript
// Tシャツ交換対象のAirtable Record IDリスト
// 詳細は管理者に確認してください
```

**追加フィールド**:
- サイズ選択: S, M, L, XL, その他
- その他サイズ: 自由入力テキスト

---

### 5. エラーハンドリング

#### エラー通知コンポーネント

**コンポーネント**: `ErrorNotification`

```javascript
// Props:
// - error: string | null
// - onClose: function

// 機能:
// - エラーメッセージを Alert コンポーネントで表示
// - 閉じるボタンで非表示化
```

#### トランザクションエラー

| エラーコード | 原因 | ユーザーメッセージ |
|-------------|------|-------------------|
| **4001** | ユーザーキャンセル | "トランザクションがキャンセルされました" |
| **-32603** | 内部エラー | "NFTの転送に失敗しました。ガス代が不足している場合は、このページの『POLの送付を申請する』から申請できます。" |
| **insufficient funds** | ガス代不足 | "ガス代が不足しています。POLをお持ちでない場合は、このページの『POLの送付を申請する』から申請できます。" |
| **その他** | 不明なエラー | "予期しないエラーが発生しました: [エラーメッセージ]" |

#### APIエラー

```javascript
// NFT取得API（/api/moralis-nfts → Alchemy）エラー
if (!resNftData.ok) {
  throw new Error(`API Error: ${resNftData.status}`);
}
// 上流（Alchemy）が失敗した場合、APIは 502 と upstreamStatus を返す

// Airtable API エラー
if (!resTokenInfo.ok) {
  console.warn(`Airtable API Error for token ${nft.token_id}: ${resTokenInfo.status}`);
  return null;
}
```

---

## データフロー

### NFT取得フロー

```mermaid
sequenceDiagram
    participant User
    participant App
    participant MetaMask
    participant API as Vercel API
    participant Alchemy
    participant Airtable

    User->>App: MetaMask接続ボタンクリック
    App->>MetaMask: eth_requestAccounts
    MetaMask-->>App: アカウント情報
    App->>MetaMask: eth_chainId
    MetaMask-->>App: チェーンID
    App->>API: GET /api/moralis-nfts
    API->>Alchemy: getNFTsForOwner (特定コントラクト)
    Alchemy-->>API: ownedNfts
    API-->>App: Moralis互換形式 { result }

    loop 各NFT
        App->>Airtable: Token情報取得
        Airtable-->>App: 商品詳細
    end

    App->>User: NFT一覧表示
```

### 交換処理フロー

```mermaid
sequenceDiagram
    participant User
    participant App
    participant MetaMask
    participant Blockchain
    participant Airtable

    User->>App: NFT選択
    App->>User: 配送情報フォーム表示
    User->>App: 情報入力・送信
    App->>App: バリデーション
    App->>User: 確認ダイアログ
    User->>App: 承認
    App->>MetaMask: NFT転送トランザクション
    MetaMask->>User: 署名要求
    User->>MetaMask: 署名
    MetaMask->>Blockchain: トランザクション送信
    Blockchain-->>App: トランザクション完了
    App->>Airtable: 注文データ保存
    Airtable-->>App: 保存完了
    App->>User: 成功通知
```

---

## セキュリティ

### 環境変数管理

**重要**: すべてのAPI KeyとシークレットはGitにコミットしないこと

#### 必須環境変数

**サーバーサイド**（Vercel管理画面で設定。ブラウザには露出しない）:

```bash
ALCHEMY_API_KEY=your_alchemy_api_key_here        # NFT取得・Polygon RPC
AIRTABLE_API_KEY=your_airtable_api_key_here
AIRTABLE_BASE_ID=your_airtable_base_id_here
AIRTABLE_NFT_TABLE_ID=your_nft_table_id_here
AIRTABLE_ORDERS_TABLE_ID=your_orders_table_id_here
NFT_CONTRACT_ADDRESS=0xe828376750fa25a27d67ba7f5e9908ed85f9738b
NFT_CONTRACT_ADDRESS_2027=0x5ecbE52F8c34888e54393b3A83cc7a838Fe0D417
# 任意: POLYGON_RPC_URL（メタデータ補完のRPCを明示する場合）
# 旧: MORALIS_API_KEY（ALCHEMY_API_KEY 未設定時のみ使用。無料枠は2026-09-01で終了）
```

**クライアントサイド**（`REACT_APP_` はビルド時にブラウザへ埋め込まれる）:

```bash
GENERATE_SOURCEMAP=false
REACT_APP_THIRDWEB_CLIENT_ID=your_thirdweb_client_id_here
REACT_APP_WALLETCONNECT_PROJECT_ID=your_walletconnect_project_id_here
```

#### セキュリティベストプラクティス

1. **API Keyの保護**
   - `.env` ファイルを `.gitignore` に追加
   - ハードコードされたキーをすべて削除
   - 本番環境ではFirebase Environment Variablesを使用

2. **クライアントサイドセキュリティ**
   - XSS対策: Reactのデフォルトエスケープを使用
   - 入力値サニタイゼーション
   - HTTPS必須（Firebase Hostingで自動）

3. **ウォレットセキュリティ**
   - ユーザーの秘密鍵は保存しない
   - トランザクション内容を明確に表示
   - 署名要求前に確認ダイアログ
   - Reown DashboardのAllowlistに利用ドメインのみを登録
   - thirdwebプロジェクトの「Allowed Domains」に利用ドメインのみを登録（後述）

4. **推奨される追加対策**
   - Content Security Policy (CSP) ヘッダー
   - サーバーサイドバリデーション（Firebase Functions）
   - Rate Limiting

---

## API仕様

### NFT取得（Alchemy NFT API v3）

2026-11-11 にMoralisから切り替え。ブラウザは自前のAPI（`/api/moralis-nfts`・`/api/collection-nfts`）だけを呼び、APIがAlchemyを呼ぶ。エンドポイント名とレスポンス形式（Moralis互換）は、フロント改修を避けるため据え置いている。

**実装**: `api/_alchemy.js`（共通処理。`_` 始まりのためVercelのルートにはならない）

| 自前API | Alchemy側 | 用途 |
|---------|-----------|------|
| `GET /api/moralis-nfts?address=&chain=` | `GET /nft/v3/{key}/getNFTsForOwner`（`contractAddresses[]` で対象コントラクトに絞る・`withMetadata=true`・`pageSize=100`） | ウォレットの保有NFT |
| `GET /api/collection-nfts?collection=&chain=` | `GET /nft/v3/{key}/getNFTsForContract`（`withMetadata=true`・`limit=100`） | コレクション内のNFT一覧 |

- ベースURL: `https://{network}.g.alchemy.com`。`chain` の対応は `polygon`→`polygon-mainnet`、`eth`→`eth-mainnet`（それ以外は 400 `Unsupported chain`）
- ページングは `pageKey` で最大10ページ（1,000件）まで
- `ALCHEMY_API_KEY` が未設定のときだけ、旧経路のMoralis（`deep-index.moralis.io/api/v2.2`）を使う

**レスポンス変換（Alchemy → Moralis互換）**:

| 返却フィールド | Alchemyの元 |
|---------------|-------------|
| `token_address` | `contract.address`（小文字化） |
| `token_id` | `tokenId`（10進文字列） |
| `amount` | `balance` |
| `contract_type` | `tokenType` |
| `name` / `symbol` | `contract.name` / `contract.symbol` |
| `token_uri` | `raw.tokenUri` |
| `metadata` | `raw.metadata`（JSON文字列。空なら `null`） |
| `normalized_metadata` | `raw.metadata`（オブジェクト） |

```json
{
  "result": [
    {
      "token_address": "0x5ecbe52f8c34888e54393b3a83cc7a838fe0d417",
      "token_id": "3",
      "contract_type": "ERC1155",
      "owner_of": "0x...",
      "amount": "1",
      "name": null,
      "metadata": "{...}"
    }
  ]
}
```

**メタデータ補完**: 2026コントラクト（`0x5ecb…d417`）でメタデータが空のトークンは、Polygon RPCで `uri(tokenId)` を呼び、IPFSからメタデータを取得して補う。RPCは `POLYGON_RPC_URL` → AlchemyのPolygon RPC → thirdweb RPC の順で使う。

**エラー**: 上流（Alchemy）が失敗した場合は `502` と `{ "error": "Failed to fetch NFT data", "upstreamStatus": <Alchemyのステータス> }` を返す。

### thirdweb（Client ID）

- フロントの `ThirdwebProvider` が `REACT_APP_THIRDWEB_CLIENT_ID` を使い、ウォレット接続とRPC（`{chain}.rpc.thirdweb.com/{clientId}`）を行う
- thirdwebのダッシュボード（team: metagrilabo／プロジェクト「Embed API key」）の **Project Settings → Domain Restrictions → Allowed Domains** に、利用ドメインが入っていないとRPCが **401** になる
- 現在の許可ドメイン（2026-11-11 設定）:

```
embed.ipfscdn.io
mltg-farm.metagri-labo.com
mlt-gweb-app2025new.vercel.app
localhost:3000
```

- ドメインを足す・変えるときは既存の行を消さずに追記する（`embed.ipfscdn.io` はミント用埋め込みで使用）。反映は最大5分

### Airtable API

**Base ID**: 環境変数 `AIRTABLE_BASE_ID` で設定

#### Token情報取得

```
GET /api/airtable-nft-info

Query Parameters:
- tokenAddress: NFTのコントラクトアドレス
- tokenId: トークンID

Response:
{
  "records": [
    {
      "id": "rec...",
      "fields": {
        "Key_ID": "rec...",
        "Thanks_Gift": "商品名",
        "Contract_ID": "0x...",
        "Token_ID": 1
      }
    }
  ]
}
```

#### 注文データ保存

```
POST /api/airtable-orders

Headers:
- Content-Type: application/json

Body:
{
  "records": [
    {
      "fields": {
        "Key_ID": "rec...",
        "Thanks_Gift": "商品名",
        "Name": "山田太郎",
        "Zip_Code": "123-4567",
        "Address": "東京都...",
        "Tel": "090-1234-5678",
        "Mail": "test@example.com",
        "Notes": "備考",
        "Size": "M",
        "Size_Other": ""
      }
    }
  ]
}
```

> **注意**: APIキーはサーバーサイドで管理されているため、クライアントから直接Airtable APIを呼び出すことはできません。必ず `/api/*` エンドポイントを使用してください。

---

## 状態管理

### グローバルState

```javascript
// ウォレット関連
const [account, setAccount] = useState("");           // 接続アカウント
const [chainId, setChainId] = useState(0);           // チェーンID
const [chainName, setChainName] = useState("");      // チェーン名

// NFT関連
const [nfts, setNfts] = useState([]);                // NFT一覧
const [selectedNft, setSelectedNft] = useState({});  // 選択NFT

// フォーム関連
const [size, setSize] = useState("");                // サイズ選択
const [otherSize, setOtherSize] = useState("");      // その他サイズ

// UI状態
const [loading, setLoading] = useState(false);       // ローディング
const [error, setError] = useState(null);            // エラーメッセージ
const [formErrors, setFormErrors] = useState({});    // フォームエラー
const [isSubmitting, setIsSubmitting] = useState(false); // 送信中
```

---

## 開発ガイドライン

### コーディング規約

#### JavaScript/React

1. **命名規則**
   - コンポーネント: PascalCase (`ErrorNotification`)
   - 関数: camelCase (`handleSubmit`)
   - 定数: UPPER_SNAKE_CASE (`API_ENDPOINT`)
   - State: camelCase (`formErrors`)

2. **関数定義**
   - コンポーネント外の関数: `const functionName = () => {}`
   - コンポーネント: `function ComponentName() {}`

3. **コメント**
   - 複雑なロジックには日本語コメント
   - 関数の説明には JSDoc形式を推奨

#### スタイル

1. **CSS**
   - Bootstrap優先使用
   - カスタムスタイルは `App.css` に集約
   - クラス名: kebab-case

2. **レスポンシブ**
   - モバイルファースト
   - メディアクエリ: 480px, 768px, 1024px

### Git ワークフロー

1. **ブランチ戦略**
   ```
   main (本番)
   └── develop (開発)
       └── feature/feature-name (機能開発)
       └── bugfix/bug-description (バグ修正)
   ```

2. **コミットメッセージ**
   ```
   種類: 簡潔な説明

   詳細な説明（オプション）

   関連Issue: #123
   ```

   **種類**:
   - `機能追加`: 新機能
   - `修正`: バグ修正
   - `改善`: 既存機能の改善
   - `リファクタリング`: コード整理
   - `ドキュメント`: ドキュメント更新
   - `セキュリティ`: セキュリティ関連

### テスト

#### 手動テスト項目

1. **ウォレット接続**
   - [ ] MetaMask接続成功
   - [ ] アカウント切り替え検知
   - [ ] ネットワーク切り替え検知

2. **NFT表示**
   - [ ] NFT一覧正常表示
   - [ ] 画像読み込み成功
   - [ ] データソート確認

3. **フォーム**
   - [ ] バリデーション動作
   - [ ] エラーメッセージ表示
   - [ ] 送信成功

4. **エラー処理**
   - [ ] トランザクションキャンセル
   - [ ] ガス代不足エラー
   - [ ] ネットワークエラー

---

## デプロイメント

### Vercel

#### WalletConnect環境変数

1. [Reown Dashboard](https://dashboard.reown.com/) でアプリ用プロジェクトを作成
2. 発行されたProject IDをVercelの `Settings` → `Environment Variables` に登録
3. 変数名は `REACT_APP_WALLETCONNECT_PROJECT_ID`
4. Productionと、必要に応じてPreviewへ適用
5. Reown側のAllowlistへ利用する本番・Previewドメインを登録
6. 環境変数の変更後にVercelを再デプロイ

Project IDの実値はリポジトリへ記載しない。

### Firebase Hosting

> 旧構成の記録です。現在の本番はVercel（`mltg-farm.metagri-labo.com`）で、NFT取得はAlchemy（`ALCHEMY_API_KEY`）を使います。以下の `REACT_APP_MORALIS_API_KEY` などは使用していません。

#### 初回セットアップ

```bash
# Firebase CLIインストール
npm install -g firebase-tools

# Firebaseログイン
firebase login

# プロジェクト初期化（既存の場合はスキップ）
firebase init hosting
```

#### デプロイ手順

```bash
# 1. 環境変数確認
# .env ファイルが正しく設定されているか確認

# 2. ビルド
npm run build

# 3. デプロイ
firebase deploy --only hosting

# 4. 確認
# デプロイ完了後、提供されたURLで動作確認
```

#### 環境変数設定（本番）

Firebase Hostingでは環境変数が直接サポートされていないため、以下のいずれかの方法を使用：

**方法1: ビルド時に注入**
```bash
# .env.production を作成
REACT_APP_MORALIS_API_KEY=production_key
REACT_APP_AIRTABLE_API_KEY=production_key

# ビルド
npm run build
```

**方法2: Firebase Functions経由**（推奨）
```javascript
// functions/index.js
const functions = require('firebase-functions');
exports.config = functions.https.onRequest((req, res) => {
  res.json({
    moralisApiKey: functions.config().moralis.key,
    airtableApiKey: functions.config().airtable.key
  });
});
```

### デプロイチェックリスト

- [ ] `.env` ファイルが `.gitignore` に含まれている
- [ ] 本番用API Keyを設定
- [ ] Vercelに `ALCHEMY_API_KEY` を設定（Production／必要ならPreview）
- [ ] thirdwebの Allowed Domains に本番・Previewドメインを設定
- [ ] Vercelに `REACT_APP_WALLETCONNECT_PROJECT_ID` を設定
- [ ] Reown Allowlistに本番・Previewドメインを設定
- [ ] 環境変数設定後に再デプロイ
- [ ] ビルドエラーがない
- [ ] テストが全て通過
- [ ] セキュリティヘッダー設定確認
- [ ] Google Analytics設定確認

---

## トラブルシューティング

### よくある問題

#### 1. NFTが表示されない

**原因**:
- Polygonネットワークに接続されていない
- API Keyが無効
- コントラクトアドレスが間違っている

**解決方法**:
```javascript
// デバッグ用ログ追加
console.log('Chain:', chainName);
console.log('Account:', account);
console.log('NFTs:', nfts);
```

#### 1-2. 「NFT情報の取得に失敗しました」（`/api/moralis-nfts` が 401／502）

**確認順**:
1. Vercelの `ALCHEMY_API_KEY` が Production に設定されているか
2. 環境変数を追加・変更した**後に**再デプロイしたか（ビルド開始後に追加した値は反映されない）
3. Alchemyダッシュボードで、使用しているApp（MLTG-Checker）の Polygon Mainnet が Enabled か
4. 401が返る場合は、まだ旧経路（Moralis）が動いている＝`ALCHEMY_API_KEY` が読めていない

#### 1-3. thirdwebのRPCが 401（`polygon.rpc.thirdweb.com/<clientId>`）

**原因**: thirdwebプロジェクトの Allowed Domains にアクセス元ドメインが無い

**解決方法**: thirdwebダッシュボード → 対象プロジェクト → Project Settings → Domain Restrictions に、ドメインを追記して保存（反映は最大5分）

#### 2. 環境変数が読み込まれない

**原因**:
- 開発サーバーが再起動されていない
- 環境変数名が `REACT_APP_` で始まっていない

**解決方法**:
```bash
# 開発サーバー再起動
npm start
```

#### 3. トランザクションが失敗する

**原因**:
- ガス代不足
- ネットワーク混雑
- コントラクトエラー

**解決方法**:
- ウォレットのPOL残高を確認し、不足時はPOL送付申請を利用
- ガス代を上げて再試行
- エラーメッセージを確認

---

## 付録

### 参考リンク

- [React公式ドキュメント](https://react.dev/)
- [ThirdWeb公式ドキュメント](https://portal.thirdweb.com/)
- [Reown Dashboard](https://dashboard.reown.com/)
- [Reown公式ドキュメント](https://docs.reown.com/)
- [Alchemy NFT API リファレンス](https://www.alchemy.com/docs)
- [Alchemy Dashboard](https://dashboard.alchemy.com/)
- [thirdweb Dashboard](https://thirdweb.com/team)
- [Moralis API リファレンス](https://docs.moralis.io/)（旧経路）
- [Airtable API リファレンス](https://airtable.com/developers/web/api/introduction)
- [Firebase Hosting ガイド](https://firebase.google.com/docs/hosting)

### 用語集

| 用語 | 説明 |
|------|------|
| **NFT** | Non-Fungible Token（非代替性トークン） |
| **MLTG** | MetagriLabo Thanks Gift |
| **Web3** | 分散型インターネット |
| **ガス代** | トランザクション手数料 |
| **POL** | Polygonネットワークのガス代に使うネイティブトークン |
| **MATIC** | POLへの移行前のトークン名称。ネットワーク追加設定の通貨名には現在もMATICが指定されている |
| **IPFS** | InterPlanetary File System（分散型ファイルシステム） |
| **SPA** | Single Page Application |

---

## 変更履歴

| バージョン | 日付 | 変更内容 | 担当者 |
|-----------|------|---------|--------|
| 1.4.0 | 2026-11-29 | POL送付申請フォームの埋め込み、受付と手動送付の運用、ガス不足時の案内を追記 | Codex |
| 1.3.0 | 2026-11-11 | NFT取得をMoralisからAlchemyへ切り替え（PR #9）。thirdwebの許可ドメインに本番・Vercelドメインを追加。環境変数・API仕様・トラブルシューティングを更新 | Claude |
| 1.2.0 | 2026-07-28 | Reown Project ID、WalletConnectモバイル接続、Allowlist設定を追記 | Codex |
| 1.1.0 | 2025-10-30 | フォームバリデーション、エラーハンドリング、UX改善追加 | Claude Code |
| 1.0.0 | 2025-01-03 | 初版作成 | - |

---

**作成者**: Claude Code
**レビュー**: -
**承認**: -

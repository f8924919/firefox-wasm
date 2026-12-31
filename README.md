# firefox-wasm セルフホスト構成

[HeyPuter/firefox-wasm](https://github.com/HeyPuter/firefox-wasm)(WebAssembly 版 Firefox)の
chrome-demo を自前サーバーでホストするための Docker + Cloudflare Tunnel 構成です。

ブラウザの中で本物の Gecko エンジン(フル Firefox UI)が動き、Web 閲覧のトラフィックは
サーバー上の WISP リレー経由で外部に出ていきます。

## 特徴

- **リリース成果物ベースの軽量ビルド** (`Dockerfile`) — Gecko 本体はコンパイルせず、
  公式リリースのエンジンを流用してフロントエンドだけをリビルド。数分でビルド完了
- **Puter ブランディングの除去** — リリース版 tarball は WISP エンドポイントが
  Puter ホストのリレー(要認可)に固定されており、そのままでは全サイトがタイムアウトする。
  ブランディング無しで Vite リビルドすることで、同一オリジンの `/wisp/` がデフォルトになる
- **日本語フォント対応** — 同梱フォントはラテン文字のみのため、Noto Sans JP を
  chrome-assets に追加して日本語の豆腐(□)表示を解消
- **ファイルダウンロードの取り出し** — 上流にはない機能。WASM Firefox 内で
  ダウンロードしたファイルを OPFS 経由で手元のブラウザのダウンロードとして
  受け取れる(`download-bridge.js`。保存先をディスクバックの OPFS に向けるため、
  大容量ファイルでタブがメモリ不足になる問題も同時に回避)
- **ソースからのフルビルド** (`Dockerfile.source`) — Gecko を WASM にコンパイルする場合用。
  ツールチェーン層分離・`sccache` + BuildKit キャッシュマウント・`wasm-opt` / `zstd` の
  最適化制御・成果物エクスポート (`--target artifacts`) に対応し、ランタイムは軽量
  `Dockerfile` と同じ `server.mjs` (ポート 8080 / 日本語フォント / 後付けシム 3 点) に統一

## 通信経路

```
[手元のブラウザ内 WASM Gecko エンジン]
   │  wss://<ホスト名>/wisp/  (WebSocket 上の WISP プロトコル)
   ▼
[Cloudflare エッジ] ── Cloudflare Tunnel ──▶ [サーバー上の cloudflared]
   ▼
[server.mjs の WISP リレー]  ── 生の TCP を中継 ──▶  [閲覧先 Web サイト]
```

- 閲覧先との TLS は WASM 内の Gecko がエンドツーエンドで確立するため、
  中継点(Cloudflare / このサーバー)から https 通信の内容は見えません
- 閲覧先から見た接続元 IP はこのサーバーの IP になります

## デプロイ

```bash
docker compose up -d --build
```

`docker-compose.yml` は 2 つの接続パターンをコメントで用意しています。

- **パターン A**(デフォルト): cloudflared がホスト上で動作。コンテナは
  `127.0.0.1:8080` のみに束縛し、トンネルの ingress を `http://localhost:8080` に向ける
- **パターン B**: cloudflared もコンテナの場合。`ports:` を外して同一ネットワークに参加させ、
  ingress を `http://firefox-wasm:8080` に向ける

TLS は Cloudflare が終端します。ページが https で配信されれば、demo 側は自動的に
`wss://<ホスト>/wisp/` に接続します。

新しいリリースに更新する場合は `docker-compose.yml` の `args` (または `Dockerfile` の
`RELEASE_TAG` / `RELEASE_BASE_URL`) をリリースタグに合わせてください。

## ソースからのビルド (`Dockerfile.source`)

BuildKit (`DOCKER_BUILDKIT=1`) を有効にして実行します。2 回目以降はツールチェーン層と
`sccache` / Cargo / pnpm のキャッシュマウントが効くため、小変更時の再ビルドが大幅に短縮されます。

```bash
# 通常ビルド (デフォルトは wasm-opt `-all -O2` 1 周 + マルチスレッド zstd + sccache)
DOCKER_BUILDKIT=1 docker build -f Dockerfile.source -t firefox-wasm:source .

# 検証用の最速・省メモリビルド (wasm-opt スキップ)
DOCKER_BUILDKIT=1 docker build -f Dockerfile.source \
  --build-arg NO_WASM_OPT=1 -t firefox-wasm:dev .

# 上流 CI 相当の最大最適化ビルド (RAM 32GB+ 推奨)
DOCKER_BUILDKIT=1 docker build -f Dockerfile.source \
  --build-arg GECKO_WASMOPT_FLAGS="-all -O4 -O3" -t firefox-wasm:maxopt .

# 別フォークの Gecko (例: ESR 追従ブランチ) を試す場合
DOCKER_BUILDKIT=1 docker build -f Dockerfile.source \
  --build-arg FIREFOX_URL=https://github.com/<owner>/<repo>.git \
  --build-arg FIREFOX_REF=<branch-or-sha> -t firefox-wasm:custom .
```

### ビルドと配信の分離 (ツールチェーン共有・成果物エクスポート・リモートキャッシュ)

- **ツールチェーン層の事前ビルド**: `--target toolchain` で LLVM / Rust / emsdk / sccache 入り
  ベースイメージだけを先に構築・キャッシュできます
- **リリース互換 tarball の取り出し**: 高スペック機や一時 VM でビルドし、成果物だけを
  GitHub Releases 等へ置いて運用サーバー側は軽量 `Dockerfile` で配信できます
  ```bash
  DOCKER_BUILDKIT=1 docker build -f Dockerfile.source \
    --target artifacts --output type=local,dest=./out \
    --build-arg ARTIFACT_TAG=v0.0.1-custom .
  # -> ./out/gecko.js-v0.0.1-custom.tar.gz, ./out/chrome-demo-v0.0.1-custom.tar.gz
  ```
- **リモート `sccache` (Cloudflare R2 / S3 等)**: 接続・認証用の環境変数ファイルを用意し、
  BuildKit secret として渡すとイメージ層に秘密情報を残さずクラウドキャッシュを共有できます
  ```bash
  DOCKER_BUILDKIT=1 docker build -f Dockerfile.source \
    --secret id=sccache_env,src=.sccache.env -t firefox-wasm:source .
  ```
  (`.sccache.env` 例: `SCCACHE_BUCKET=...`, `SCCACHE_ENDPOINT=https://<account>.r2.cloudflarestorage.com`, `SCCACHE_REGION=auto`, `AWS_ACCESS_KEY_ID=...`, `AWS_SECRET_ACCESS_KEY=...`)

## セキュリティ上の注意

- **公開した `/wisp/` は誰でも使える TCP リレーになります。**
  URL を知っている人は誰でも、このサーバーを踏み台にして任意のホストへ接続できます。
  インターネットに公開する場合は Cloudflare Access 等での認証を強く推奨します
- wisp-js のデフォルト設定により、ループバック / プライベート IP への中継は
  拒否されます(SSRF 対策)。環境変数 `WISP_ALLOW_PRIVATE=1` でこの保護を緩められますが、
  内部ネットワークへ意図的に到達させたい場合以外は設定しないでください
- コンテナは非 root(`node` ユーザー)で動作します

## ライセンス

このリポジトリのファイル(Dockerfile / server.mjs / compose 構成)は [MIT License](LICENSE) です。

アップストリームの [HeyPuter/firefox-wasm](https://github.com/HeyPuter/firefox-wasm) は
MPL-2.0 でライセンスされています。このリポジトリはそのコードを含まず、
ビルド時に取得して利用します。

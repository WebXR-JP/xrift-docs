---
sidebar_position: 2
---

# コマンドリファレンス

xrift-cli で利用可能なコマンドの一覧です。

## 認証コマンド

### xrift login

ブラウザベースの認証を行います。

```bash
xrift login
```

ブラウザが開き、XRift アカウントでログインできます。

### xrift logout

現在のセッションからサインアウトします。

```bash
xrift logout
```

### xrift whoami

現在ログインしているユーザー情報を表示します。

```bash
xrift whoami
```

## プロジェクト管理

### xrift create

新しいプロジェクトを作成します。サブコマンドなしで実行すると、対話型で作成するプロジェクトの種類を選択できます。

```bash
xrift create                          # 対話型で種類を選択
xrift create world [name] [options]   # ワールドプロジェクトを作成
xrift create item [name] [options]    # アイテムプロジェクトを作成
```

### オプション（`xrift create world` / `xrift create item` 共通）

| オプション | 説明 |
|-----------|------|
| `--here` | 現在のディレクトリにプロジェクトを作成 |
| `-t, --template <repository>` | 使用するテンプレートリポジトリを指定 |
| `--skip-install` | 依存関係のインストールをスキップ |
| `-y, --no-interactive` | 対話モードをスキップ（デフォルト値を使用） |

デフォルトのテンプレートはそれぞれ以下です。

| コマンド | デフォルトテンプレート |
|---------|-------------------|
| `xrift create world` | `WebXR-JP/xrift-test-world` |
| `xrift create item` | `WebXR-JP/xrift-item-template` |

### 例

```bash
# 対話形式で種類を選択してプロジェクトを作成
xrift create

# ワールドプロジェクトを対話形式で作成
xrift create world my-world

# アイテムプロジェクトを対話形式で作成
xrift create item my-item

# 対話なしでプロジェクトを作成
xrift create world my-world -y

# 現在のディレクトリに作成
xrift create item --here
```

## デプロイ

### xrift upload

`xrift.json` の内容からプロジェクト種別を自動判定してアップロードします。サブコマンドで明示的に指定することも可能です。

```bash
xrift upload                # xrift.json から種別を自動判定
xrift upload world          # ワールドをアップロード
xrift upload item           # アイテムをアップロード
xrift upload avatar <file>  # アバターをアップロード
```

### オプション

| オプション | 説明 |
|-----------|------|
| `--skip-check` | アップロード前のセキュリティチェックをスキップ（ワールドとアイテムのみ） |

### xrift upload world

ワールドを XRift プラットフォームにアップロードします。

```bash
xrift upload world
```

アップロード前に、`xrift.json` で定義されたビルドスクリプトが自動的に実行されます。新規ワールドの場合は、タイトルや説明などのメタデータの入力を求められます。

アップロード後、コードの審査が自動的に行われます（通常数分で完了します）。審査に通過すると、そのバージョンでワールドに入れるようになります。審査に落ちた場合は、最後に審査を通過したバージョンのままとなります。

新しいワールドは限定公開（URL を知っている人だけが入れる状態）で作られ、審査に通過してもワールド一覧には出ません。一覧に出すには、ワールドの詳細ページの「設定」で「ワールド一覧に公開する」をオンにします。

### xrift upload item

アイテムを XRift プラットフォームにアップロードします。

```bash
xrift upload item
```

アップロード前に、`xrift.json` で定義された `item.buildCommand` が自動的に実行されます。新規アイテムの場合は、タイトル（必須）と説明（任意）の入力を求められます。

アップロード後、コードの審査が自動的に行われます。審査に通過すると、インベントリから各ワールドで使用できるようになります。新しいアイテムは限定公開で作られ、ほかの人に公開するには、アイテムの詳細ページで「アイテムを公開する」をオンにします。

### xrift upload avatar

VRM ファイルを、新しいアバターとして XRift に登録します。`xrift.json` は不要で、どのディレクトリからでも実行できます。CLI 0.28.0 以降で使えます。

```bash
xrift upload avatar ./my-avatar.vrm
xrift upload avatar ./my-avatar.vrm --name "My Avatar"
```

| オプション | 説明 |
|-----------|------|
| `--name <name>` | アバターの名前（1〜50 文字）。省略すると、拡張子を除いたファイル名になります |

ファイルは、アップロードの前に手元で自動的に最適化されます（10 秒前後）。完了するとアバターのページの URL が表示されます。このアバターに切り替えるには、そのページで「使用する」を押します。

- **対応ファイル**: VRM 0.x / 1.0 の `.vrm`・`.vrm.glb`・`.glb`（500MB まで。最適化した後の大きさは 100MB まで）
- **画像の形式**: VRM の中の画像は PNG と JPEG だけに対応しています
- **差し替え**: 実行するたびに新しいアバターとして登録されます。登録済みのアバターの差し替えはできません

最適化した後も 100MB を超えるファイル、KTX2 や WebP の画像を含むファイルの登録と、登録済みのアバターの差し替えは、ブラウザの「アバター」の画面で行ってください。

:::note
最初の 1 回だけ、最適化ツール（約 300MB）を `~/.xrift/avatar-tools` に入れます。最適化には GPU（WebGPU）を使うため、GPU の無い Linux（CI など）では、Vulkan のソフトウェア実装（Mesa の lavapipe など）が必要です。
:::

## セキュリティチェック

### xrift check

ビルド成果物に対してコードセキュリティチェックを実行します。`xrift.json` の内容からプロジェクト種別を自動判定します。

```bash
xrift check                 # xrift.json から種別を自動判定
xrift check world           # ワールドのビルド成果物をチェック
xrift check item            # アイテムのビルド成果物をチェック
```

### オプション

| オプション | 説明 |
|-----------|------|
| `--build` | チェック前にビルドコマンドを実行 |
| `--ignore-warnings` | 警告（REVIEW）を無視し、REJECT のみで失敗扱いにする |
| `--json` | 結果を JSON 形式で出力 |

### 例

```bash
# ビルドと合わせてチェックを実行
xrift check --build

# CI で使いやすい JSON 出力
xrift check item --json

# 警告は通して、重大な違反のみで失敗させる
xrift check world --ignore-warnings
```

チェック結果は APPROVE / REVIEW / REJECT の 3 段階で分類され、REJECT があると終了コード 1 で終了します。

## ユーティリティ

### --version, -v

インストールされているバージョンを表示します。

```bash
xrift --version
xrift -v
```

### --help, -h

ヘルプ情報を表示します。

```bash
xrift --help
xrift -h
```

### --verbose

詳細なデバッグ出力を表示します。

```bash
xrift --verbose <command>
```

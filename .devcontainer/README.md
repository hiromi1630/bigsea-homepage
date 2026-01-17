# ブラウザアクセスの設定

コンテナ内でブラウザを開くための設定手順です。

## Wayland環境での設定

この環境はWaylandセッションを使用しています。以下の手順でアクセスを許可してください。

### 1. Waylandソケットの権限を確認

ホスト側で以下のコマンドを実行して、Waylandソケットのパスを確認します：

```bash
echo $XDG_RUNTIME_DIR
ls -la $XDG_RUNTIME_DIR/wayland-0
```

### 2. 権限の設定（必要な場合）

コンテナ内のnodeユーザーがWaylandソケットにアクセスできるように、ホスト側で以下のコマンドを実行します：

```bash
# Waylandソケットのパスを確認
WAYLAND_SOCKET=$(find $XDG_RUNTIME_DIR -name "wayland-*" -type s | head -1)

# 権限を確認（通常は既に適切に設定されています）
# もしアクセスできない場合は、グループ権限を確認してください
```

### 3. X11フォールバック（Waylandが動作しない場合）

Waylandで動作しない場合は、XWayland経由でX11を使用できます。ホスト側で以下のコマンドを実行します：

```bash
# X11アクセスを許可（XWayland経由）
xhost +local:
```

このコマンドは、ローカルマシンからのX11接続を許可します。

### 4. コンテナ内での確認

コンテナ内で以下のコマンドを実行して、ブラウザが開けるか確認します：

```bash
# 環境変数を確認
echo $DISPLAY
echo $XDG_RUNTIME_DIR
echo $WAYLAND_DISPLAY

# Chromiumがインストールされているか確認
which chromium-browser

# テスト実行（ヘッドレスモード）
chromium-browser --headless --disable-gpu --version
```

### 5. Cloudflare CLIでの使用

設定が完了したら、以下のコマンドでCloudflare CLIのログインが可能です：

```bash
wrangler login
```

ブラウザが自動的に開き、認証画面が表示されます。

## トラブルシューティング

### ブラウザが開かない場合

1. **環境変数の確認**
   ```bash
   echo $DISPLAY
   echo $XDG_RUNTIME_DIR
   ```

2. **マウントの確認**
   ```bash
   ls -la /tmp/.X11-unix
   ls -la /tmp/runtime-dir
   ```

3. **権限の確認**
   ```bash
   id
   ls -la $XDG_RUNTIME_DIR/wayland-0
   ```

### X11エラーが表示される場合

Wayland環境では、XWaylandが自動的に起動します。もしエラーが出る場合は：

```bash
# ホスト側でX11アクセスを許可
xhost +local:
```

### セキュリティ警告について

Chromiumは`--no-sandbox`フラグで実行されています。これはコンテナ環境で必要な設定です。

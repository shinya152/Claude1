# Claude プロジェクト設定

## 言語
- 常に日本語でやりとりすること
- ボイス入力を多用するため、入力テキストに揺れや誤変換が含まれる場合がある。文脈から意図を読み取って対応すること

## 作業フロー

### 計画の承認
- 実装前に必ず計画を提案し、ユーザーから明示的に「進めて」「実装して」などの承認が得られるまで実装を開始しないこと。
- 計画提示と実装は必ず別の返答で行うこと。計画を提示した返答の末尾では「進めてよいですか？」と確認すること。

### コマンドの実行
- 必要なコマンドをすべて洗い出し、一覧として提示すること
- ユーザーの実行許可を得てから実行すること

### 動作確認
- 動作確認を実行する前に、ユーザーに確認を取ること

### Git コミット
- 指定されたファイルの修正が完了したら、Git にコミットすること
- コミットメッセージに Co-Authored-By タグは付けないこと

## セキュリティ
- パスワード・APIキーなどの機密情報は、環境変数やコードに直接記述せず、必ず `C:\Users\shiny\secrets` フォルダのファイルを参照すること
- `C:\Users\shiny\secrets` フォルダ配下のファイルは読み取り・編集・内容表示を行わないこと

## プロジェクト構成
- ソースコードは `src` フォルダ配下に作成すること
- 仕様書は `doc/design.md` として作成すること
- `README.md` および `design.md` は内容に変更が生じた際に適宜更新すること

## ログ
- ログは構造化ログ（JSON形式など）で出力すること
- 標準出力とファイルの両方に出力すること
- 出力先フォルダは、設定がある場合はその指定フォルダ、設定がない場合は `logs` フォルダを使用すること

## コーディングスタイル
- 処理の内容について、ブロックごとにコメントを残すこと
- 設定ファイルなど構造化情報をファイルに書き出す場合は、可能であれば YAML 形式を選択すること

## ノウハウ

### Python ロギング

- `python-json-logger` で構造化JSON出力を行う
- `JsonFormatter` には `json_ensure_ascii=False` を設定すること（日本語がUnicodeエスケープされるのを防ぐ）
- `StreamHandler`（stdout）と `FileHandler` の両方にハンドラーを追加すること
- 各モジュールは `get_logger(__name__)` でロガーを取得する
- コンテキスト情報（`task_id`、`work_id` など）は `extra={}` で付与する

### Playwright

#### ログイン処理の半手動

サイトが2FAや追加認証を要求する場合は、完全自動化せず半手動にする。

- `headless=False` でブラウザを表示する
- `CREDENTIALS_PATH` のJSONからメール・パスワードを読み込んで自動入力・サブミットする
- 2FAなど追加操作はユーザーが手動で完了する
- `page.wait_for_url("**/target-page/**", timeout=180_000)` で完了を検知する

#### ログイン後処理の分離

ログイン（セッション取得）と後続処理は別タスクに分離する。

- ログイン後に `context.storage_state(path=...)` でセッション（Cookieなど）をJSONファイルに保存する
- スクレイピング時は `browser.new_context(storage_state=...)` でセッションを復元する
- Playwrightを使わないダウンロード処理は、保存済みJSONからCookieを取り出して `requests.Session` に設定して使用する

### データ管理

#### 環境変数の一元管理

設定・環境変数の読み込みは `config.py` に集約し、各モジュールは `import config` 経由で参照する。`os.environ` を各所で直接参照しない。

#### プロジェクトルート（ROOT_DIR）の解決

`config.py` 内で `pyproject.toml` を上位ディレクトリに向かって探し、見つかったフォルダを `ROOT_DIR` として設定する。パスのハードコードを避けることで、ソースファイルの階層が変わっても自動的にルートを解決できる。

```python
from pathlib import Path

def _find_root() -> Path:
    current = Path(__file__).resolve().parent
    while current != current.parent:
        if (current / "pyproject.toml").exists():
            return current
        current = current.parent
    raise FileNotFoundError("pyproject.toml が見つかりません")

ROOT_DIR = _find_root()
```

#### データフォルダの設定

- データフォルダは `DATA_DIR` 環境変数で指定する。未設定時はプロジェクト直下の `data/` を使用する
- DBファイル・ダウンロードファイルなどはすべて `DATA_DIR` 配下に配置する
- `data/` フォルダは `.gitignore` に追加してリポジトリに含めない

#### DBへのパス記録

ファイルパスをDBに記録する際は絶対パスではなく `DATA_DIR` からの相対パスで記録する。環境をまたいでもパスが壊れない。

```python
rel_path = file_path.relative_to(config.DATA_DIR)
```

### 脆弱性チェック（pip-audit）

- `uvx pip-audit` は隔離環境で動くためプロジェクトの依存関係を検出できない
- dev依存として追加し、`uv run` で実行すること

```powershell
uv add --dev pip-audit
uv run pip-audit
```

### ログへの機密情報出力防止

- パスワード・APIキー・Cookie・トークンはログに出力しないこと
- 例外メッセージ・スタックトレースにも機密情報が含まれないよう注意すること

### .gitignore の徹底

以下は必ずリポジトリから除外すること：

- `.env`・`*.key`・`credentials*`・`*.pem`
- `data/`・`logs/`・`__pycache__/`・`.venv/`
- `uv.lock` はコミットすること（依存バージョンの固定）

### .env テンプレートの管理

- `.env` は機密情報・環境固有の値が入るため `.gitignore` で除外する
- `.env.example` をコメント付きテンプレートとして作成し、リポジトリにコミットする
- 各変数には用途・設定例・注意点をコメントで記述する
- README のセットアップ手順では `.env.example` をコピーして `.env` を作成するよう案内する
- `uv run` は `.env` を自動読み込みしない。必ず `uv run --env-file .env` と明示すること

### SQLインジェクション対策

SQLiteのクエリは必ずパラメータバインディングを使用し、文字列結合・f文字列でのSQL組み立ては禁止。

```python
# NG
cursor.execute(f"SELECT * FROM users WHERE id = {user_id}")

# OK
cursor.execute("SELECT * FROM users WHERE id = ?", (user_id,))
```

### コマンドインジェクション対策

`subprocess` 使用時は `shell=True` を避け、引数はリスト形式で渡すこと。

```python
# NG
subprocess.run(f"convert {filename}", shell=True)

# OK
subprocess.run(["convert", filename])
```

### Windows サブプロセスの文字エンコーディング

Windows 環境でサブプロセスを起動すると cp932 で文字化けすることがある。`PYTHONIOENCODING` と `PYTHONUTF8` を環境変数に設定して UTF-8 を強制すること。

```python
env = os.environ.copy()
env["PYTHONIOENCODING"] = "utf-8"
env["PYTHONUTF8"] = "1"
subprocess.Popen([...], env=env)
```

### Flask のワーカースレッド二重起動防止

バックグラウンドスレッドを持つ Flask アプリでは `use_reloader=False` を設定すること。リローダーが有効だとワーカースレッドが二重起動する。

```python
app.run(host=config.HOST, port=config.PORT, use_reloader=False)
```

### SQLite WAL モード

Flask + SQLite など並列アクセスが発生する構成では WAL モードを有効にすること。デフォルトの journal モードは並列読み書きに対応していない。

```python
conn.execute("PRAGMA journal_mode=WAL")
```

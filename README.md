# Coffee Log API

コーヒー抽出ログを記録するためのFastAPI学習用APIです。

`coffee-log-cli` の次に、FastAPI・Pydantic・SQLite による CRUD API の基礎を学ぶため、AIの解説を受けながら本人が実装した学習用リポジトリです。主成果物であるWebアプリ [Your Drip](https://github.com/minamoto2000/coffee-log-web) の前段階にあたります。

## 現在できること

- FastAPIでAPIを起動できる
- SQLiteにコーヒーログを保存できる
- GET /logs でログ一覧を取得できる
- GET /logs/{log_id} でログを1件取得できる
- POST /logs でログを作成できる
- PUT /logs/{log_id} で overall_score を更新できる
- DELETE /logs/{log_id} でログを削除できる
- Swagger UI でAPIの動作確認ができる

## 使用技術

- Python
- FastAPI
- Pydantic
- SQLite
- Uvicorn

## 起動方法

Python 3.10 以上と Git が必要です。

1. リポジトリを取得します。

   ```bash
   git clone https://github.com/minamoto2000/coffee-log-api.git
   cd coffee-log-api
   ```

2. 仮想環境を作成します。`python` コマンドがない環境では `python3 -m venv .venv` を実行します。

   ```bash
   python -m venv .venv
   ```

3. 仮想環境を有効化します。

   macOS / Linux:

   ```bash
   source .venv/bin/activate
   ```

   Windows PowerShell:

   ```powershell
   .\.venv\Scripts\Activate.ps1
   ```

4. 依存パッケージを入れて起動します。

   ```bash
   pip install -r requirements.txt
   uvicorn main:app --reload
   ```

起動時に、リポジトリ直下へ SQLite のデータベースファイル `coffee_logs.db`（Git管理外）が自動作成されます。

起動後、Swagger UIでAPIを確認できます。

```text
http://127.0.0.1:8000/docs
```

## API一覧

| Method | Path | 内容 |
| --- | --- | --- |
| GET | /logs | ログ一覧を取得 |
| GET | /logs/{log_id} | 指定したログを1件取得 |
| POST | /logs | ログを作成 |
| PUT | /logs/{log_id} | 指定したログの overall_score を更新 |
| DELETE | /logs/{log_id} | 指定したログを削除 |

## 位置づけと後続リポジトリでの改善

本リポジトリは、単一ファイル（`main.py`）の学習用実装として凍結しています。入力検証の厳密化・責務分離・トランザクション・自動テストは、後続の [coffee-log-web](https://github.com/minamoto2000/coffee-log-web)（Your Drip）側で設計・整備しています。

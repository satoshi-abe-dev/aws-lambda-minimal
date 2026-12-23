# pytest のメモ

このサンプルのテストに使っている pytest について、仕組みと使い方をまとめたメモ。手順書の 6 章と 9 章にある `pytest` の実行が、何をしているのかの説明にあたる。

## pytest とは

Python のテストを自動で実行するツール。「プログラムが期待どおりに動くか」の確認を、手作業ではなく機械が行う。

| 項目 | 内容 |
|---|---|
| 種類 | Python のテスト用のツール（Python の標準機能ではなく、`pip` で入れる） |
| このサンプルでの入れ方 | `requirements-dev.txt` に `pytest` と書いてあり、`pip install -r requirements-dev.txt` で `.venv` の中に入る |
| 使い方 | `pytest` コマンド |
| テストの対象 | `src/app.py` の `lambda_handler` |
| AWS への接続 | しない。手元の Mac の中だけで動く |

デプロイして `curl` で確かめる方法に比べると、数秒で終わり、料金もかからない。コードを変えたあと、それまでの動きを壊していないかをすぐ確かめられる。

## どのファイルと関数が実行されるか

`pytest` を実行すると、実行したフォルダの下をサブフォルダも含めて探し、次の条件に当てはまるものだけを実行する。

| 対象 | 条件 |
|---|---|
| ファイル | 名前が `test_*.py` か `*_test.py` |
| 関数 | 名前が `test_` で始まる（`Test` で始まるクラスの中の `test_` で始まるメソッドも対象） |

このサンプルの場合は次のとおり。

| フォルダ | 中身 | 実行されるか |
|---|---|---|
| `tests` | `test_app.py` | 実行される。`test_` で始まる関数 4 つが対象 |
| `src` | `app.py` | 実行されない。ファイル名が `test_` で始まらない |
| `docs` | `.md` ファイルだけ | 実行されない。`.py` がない |
| `private` | 条件に当てはまるファイルなし | 実行されない |

- `tests` フォルダ限定の決まりではない。`test_*.py` という名前のファイルを `docs` や `private` に置いても実行される。テストを `tests` にまとめているのは、このサンプルの置き方である。
- `tests/test_app.py` の中の `make_event` のように、`test_` で始まらない関数は、テストとしては実行されない。`test_` の関数から道具として呼ばれる。
- 探す場所や名前の決まりを変える設定ファイル（`pytest.ini`、`pyproject.toml` など）は、このサンプルにない。pytest の標準の決まりのまま動いている。

## テストの中身

`tests/test_app.py` には、`test_` で始まる関数が 4 つある。

| テスト | 確かめていること |
|---|---|
| `test_with_name` | `name=Taro` を渡すと `Hello, Taro!` が返る |
| `test_without_name` | `name` がなければ `Hello, World!` が返る |
| `test_with_empty_name` | `name` が空文字でも `Hello, World!` が返る |
| `test_with_japanese_name` | `name=太郎` で `Hello, 太郎!` が返る |

各テストは、次の 3 つの流れでできている。

```python
def test_with_name():
    response = lambda_handler(make_event({"name": "Taro"}), None)   # 1. 入力を作ってハンドラを呼ぶ

    assert response["statusCode"] == 200                            # 2. 結果を assert で確かめる
    assert response["headers"]["Content-Type"] == "application/json"
    assert json.loads(response["body"]) == {"message": "Hello, Taro!"}
```

1. `make_event` で、API Gateway から Lambda に渡されるイベント（辞書）と同じ形のデータを作り、`lambda_handler` に渡す。
2. 返ってきた結果を `assert` で確かめる。

`assert` は、「この条件が成り立つはず」という宣言。成り立てばそのまま次に進み、成り立たなければ、そのテストは失敗になる。

## 結果の見方

すべて成功したとき。

```
....                                                                     [100%]
4 passed in 0.01s
```

- `.` は 1 つのテストの成功を表す。`4 passed` は 4 つとも成功したことを表す。
- 成功したテスト名も 1 つずつ表示したいときは、`pytest -v` を使う。

`test_with_name` の期待値を `Hello, Jiro!` に書き換えて、失敗させたときの表示。

```
F...                                                                     [100%]

=================================== FAILURES ===================================
________________________________ test_with_name ________________________________

    def test_with_name():
        response = lambda_handler(make_event({"name": "Taro"}), None)

        assert response["statusCode"] == 200
        assert response["headers"]["Content-Type"] == "application/json"
>       assert json.loads(response["body"]) == {"message": "Hello, Jiro!"}
E       AssertionError: assert {'message': 'Hello, Taro!'} == {'message': 'Hello, Jiro!'}

tests/test_app.py:31: AssertionError
=========================== short test summary info ============================
FAILED tests/test_app.py::test_with_name - AssertionError: assert {'message':...
========================= 1 failed, 3 passed in 0.01s ==========================
```

| 表示 | 意味 |
|---|---|
| `F` | 失敗したテスト（`.` が成功） |
| `>` が付いた行 | 成り立たなかった `assert` |
| `E` が付いた行 | 実際の値（`Hello, Taro!`）と期待した値（`Hello, Jiro!`）の違い |
| `tests/test_app.py:31` | 失敗した場所（ファイルと行番号） |
| `Captured stdout call` | そのテストの間に `print` で出た内容（`lambda_handler` の `print` が表示される） |
| 最終行 | 失敗と成功の数（`1 failed, 3 passed`） |

失敗の原因は、コードが間違っているか、テストの期待値が間違っているかのどちらか。表示された実際の値と期待値を見比べて判断する。

## 実行する範囲を絞る

```bash
pytest                                     # 見つかったテストをすべて実行する
pytest tests/test_app.py                   # このファイルだけ
pytest tests/test_app.py::test_with_name   # この関数だけ
pytest -k japanese                         # 名前に japanese を含むテストだけ
pytest -v                                  # テスト名を 1 つずつ表示する
```

## テストを足す

`tests/test_app.py` に、`test_` で始まる関数を書き足す。登録の作業はなく、次の `pytest` で自動的に実行される。

```python
def test_with_symbol_name():
    response = lambda_handler(make_event({"name": "A&B"}), None)

    assert json.loads(response["body"]) == {"message": "Hello, A&B!"}
```

関数名の頭に `test_` が付いていないと、書いても実行されない。

## 関連

- 手順: [getting-started.md](getting-started.md) の 6 章（ローカルでのテスト）と 9 章（コードを変更して再デプロイする）
- 用語と仕組み: [aws-study-notes.md](aws-study-notes.md)
- 公式ドキュメント: [pytest documentation](https://docs.pytest.org/)

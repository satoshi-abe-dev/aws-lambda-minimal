# pytest のメモ

このサンプルでは、`pytest` というコマンドでテストを実行している。このメモは、プログラミングやテストを初めて扱う場合を想定して、「テストとは何か」から順に説明する。手順書の 6 章と 9 章にある `pytest` の実行が、何をしているのかの説明にあたる。

## 1. テストとは何か

テストは、「作ったプログラムが、思ったとおりに動くか」を確かめる作業。

このサンプルのプログラム（`src/app.py`）は、`name` という名前を受け取って、`Hello, 名前!` という挨拶を返す。たとえば、次のように動く。

| 受け取るもの | 返すもの |
|---|---|
| `name=Taro` | `Hello, Taro!` |
| `name` なし | `Hello, World!` |

この動きを確かめるには、2 つの方法がある。

| 方法 | 手間 |
|---|---|
| AWS にデプロイして、`curl` で API を呼び出し、返ってきた結果を目で見る | デプロイに数十秒から数分かかる。確かめたいパターン（`name` あり、なし、日本語など）の数だけ、呼び出して見る必要がある |
| 確かめたい内容を「テスト」として書いておき、コマンド 1 つで機械に確かめさせる | 数秒で終わる。AWS は使わないので、料金もかからない |

後者の方法に使う道具が pytest。

お店にたとえると、開店前に、レシピどおりに作れるかを台所で試作して確かめることにあたる（用語集は [aws-study-notes.md](aws-study-notes.md)）。お客さん（インターネット）に出す前に、手元で確かめておく。

## 2. pytest とは何か

Python のテストを、自動で実行してくれる道具。

| 項目 | 内容 |
|---|---|
| 種類 | Python 用のテストの道具。Python に最初から入っているものではなく、あとからインストールする（3〜5 の節で説明する） |
| 使い方 | ターミナルで `pytest` と入力して実行する |
| 何をテストするか | `src/app.py` の `lambda_handler`（リクエストが来るたびに Lambda が呼び出す関数） |
| AWS への接続 | しない。手元の Mac の中だけで動く |

「関数」は、名前を付けた処理のまとまり。Python では `def 名前():` の形で書く。

## 3. requirements-dev.txt とは

pytest は Python に最初から入っていないため、使う前にインストールする。`requirements-dev.txt` は、何をインストールするかを書いておくファイル。リポジトリの一番上にある。

中身は、次の 1 行だけ。

```
pytest
```

| 項目 | 内容 |
|---|---|
| 種類 | ただのテキストファイル（拡張子が `.txt`） |
| 書き方 | インストールしたい道具の名前を、1 行に 1 つずつ書く。道具が増えたら、行を足す |
| 名前の意味 | `requirements` は「必要なもの」、`dev` は「開発用」（development）。開発用は、プログラムを作る間だけ手元で使うという意味 |
| AWS に送られるか | 送られない。Lambda は `src/` の中身だけを受け取るため、pytest は AWS に入らない |

ファイルの名前に決まりはない。`-dev` は、慣習で付けている。

一覧表にしておく理由は、道具をまとめてインストールできるため。`pip install pytest` と直接打っても pytest はインストールできるが、一覧表があれば、別の Mac でも同じコマンド 1 つで、同じ道具がインストールされる。道具が増えても、同じコマンドで済む。

### いつ使うか

`requirements-dev.txt` は、プログラムとして実行されない。読むのは、`pip install -r requirements-dev.txt` を実行したときの `pip` だけ。

| 場面 | 読まれるか |
|---|---|
| `pip install -r requirements-dev.txt` を実行したとき | 読まれる。書かれた道具（pytest）がインストールされる |
| `pytest` を実行したとき | 読まれない。インストール済みの pytest が動くだけ |
| `sam build` や `sam deploy` を実行したとき | 読まれない。SAM が見るのは `src/` の中だけで、このファイルは `src/` の外にある |

実行するのは、`.venv` を作った直後の 1 回。pytest は `.venv` に残るので、2 回目以降は実行しない。次の場合は、もう一度実行する。

- `.venv` を作り直したとき
- 別の Mac で環境を作るとき
- `requirements-dev.txt` に道具を足したとき

### requirements.txt との関係

どちらも、インストールする道具を 1 行に 1 つずつ書いたファイル。違いは、その道具を使う場所にある。

| ファイル | 書く道具 | 具体例 | 使う場所 | このサンプルにあるか |
|---|---|---|---|---|
| `requirements.txt` | プログラムが動くのに必要な道具 | `requests`（外部の Web API を呼び出す）、`pandas`（表のデータを処理する） | 本番（このサンプルでは AWS 上の Lambda） | ない |
| `requirements-dev.txt` | 開発中だけ使う道具 | `pytest`（テストを実行する）、`black`（コードの見た目を整える）、`flake8`（コードの書き方の間違いを見つける） | 手元の Mac | ある（pytest の 1 行） |

- `requirements.txt` がないのは、`src/app.py` が、Python に最初から入っている `json` しか使っていないため。追加でインストールする道具がない。
- Lambda で使う道具が増えたときは、`src/requirements.txt` を作って書く。`sam build` がこのファイルを読み、書かれた道具を、コードと一緒にまとめて Lambda に送る。
- ファイル名の決まりは、片方だけにある。`sam build` が読む名前は、`src/` に置いた `requirements.txt` と決まっている。`requirements-dev.txt` の名前は自由で、`pip install -r` に渡せば、どの名前でも読める。

### requirements.txt の中身をインストールする

`requirements-dev.txt` と同じ書き方で、`-r` の後ろのファイル名だけを変える。

```bash
pip install -r requirements.txt
```

インストールする人は、場面で変わる。

| 場面 | インストールする人 |
|---|---|
| 手元の Mac で、`requirements.txt` の道具を使いたいとき | 自分で `pip install -r requirements.txt` を実行する（`.venv` に入った状態で） |
| Lambda（AWS 上）で使う道具 | `sam build` が自動で行う。`src/requirements.txt` を読み、書かれた道具をコードと一緒にまとめて Lambda に送る |

- Lambda のために、自分で `pip install` を実行する必要はない。`sam build` が代わりに実行する。
- 手元の Mac で `src/app.py` を動かして確かめたいときは、同じ道具が Mac にも要る。その場合は、自分で上のコマンドを実行する。
- 2 つのファイルをまとめてインストールするときは、`-r` を並べて書く。

  ```bash
  pip install -r requirements.txt -r requirements-dev.txt
  ```

- このサンプルには `requirements.txt` がない。道具が増えたときに、`src/requirements.txt` を作って道具の名前を書き、`sam build` を実行する。

## 4. .venv（仮想環境）とは

このサンプル専用の、Python の道具の置き場。「仮想環境」と呼ぶ。

| 項目 | 内容 |
|---|---|
| 実体 | プロジェクトのフォルダの中にできる `.venv` というフォルダ |
| 作り方 | `python3.14 -m venv .venv`（手順書の 6 章） |
| 役割 | 道具のインストール先。ここにインストールすると、Mac 全体の Python に道具が混ざらない |
| 入り方 | `source .venv/bin/activate`。入ると、画面の行の先頭に `(.venv)` と出る |
| 出方 | `deactivate` |
| Git での扱い | `.gitignore` に書いてあり、GitHub には載せない（`requirements-dev.txt` があれば、いつでも作り直せるため） |

`.venv` は、「このサンプル用の道具箱」にあたる。pytest はこの箱の中にインストールする。箱に入った状態でないと、`pytest` と打っても、見つからないというエラーになる。

## 5. pytest をインストールするコマンド

`requirements-dev.txt` と `.venv` が揃ったら、次のコマンドで pytest をインストールする。

```bash
pip install -r requirements-dev.txt
```

| 部分 | 意味 |
|---|---|
| `pip` | Python の道具をインストールするコマンド |
| `install` | インストールする |
| `-r` | 「あとに書いたファイルを読んで」という指定（`-r` は requirement、必要なもの） |
| `requirements-dev.txt` | 読むファイル（インストールしたい道具の一覧表） |

実行すると、`pip` が `requirements-dev.txt` を読み、書かれている道具（pytest）をインターネットから取り寄せて、`.venv` の中にインストールする。

インストールから使うまでの流れをまとめると、次のとおり。

| 順番 | コマンド | 結果 |
|---|---|---|
| 1 | `python3.14 -m venv .venv` | 道具箱（`.venv`）ができる |
| 2 | `source .venv/bin/activate` | 道具箱に入る |
| 3 | `pip install -r requirements-dev.txt` | 一覧表のとおりに、道具箱へ pytest がインストールされる |
| 4 | `pytest` | インストールした pytest を使う |

1〜3 は最初の 1 回でよい。2 回目からは、2 の `activate` のあと、4 を実行する（ターミナルを開き直したときは、2 をやり直す）。

## 6. テストの正体は「関数」

pytest のテストは、特別なものではなく、普通の Python の関数。名前の付け方に決まりがあり、`test_` で始まる関数が、テストとして扱われる。

`tests/test_app.py` には、`test_` で始まる関数が 4 つある。

| テスト（関数の名前） | 確かめていること |
|---|---|
| `test_with_name` | `name=Taro` を渡すと `Hello, Taro!` が返る |
| `test_without_name` | `name` を渡さないと `Hello, World!` が返る |
| `test_with_empty_name` | `name` が空（何も入っていない）でも `Hello, World!` が返る |
| `test_with_japanese_name` | `name=太郎` を渡すと `Hello, 太郎!` が返る |

## 7. テスト 1 つの中身

`test_with_name` を例に、1 行ずつ見る。

```python
def test_with_name():
    response = lambda_handler(make_event({"name": "Taro"}), None)

    assert response["statusCode"] == 200
    assert response["headers"]["Content-Type"] == "application/json"
    assert json.loads(response["body"]) == {"message": "Hello, Taro!"}
```

| 行 | 何をしているか |
|---|---|
| `def test_with_name():` | `test_with_name` という名前の関数（テスト）を作る |
| `response = lambda_handler(...)` | 確かめたい関数 `lambda_handler` を呼び出し、返ってきた結果を `response` という名前で持っておく |
| `assert response["statusCode"] == 200` | 結果のステータスコードが 200（HTTP で「成功」を表す番号）であることを確かめる |
| `assert response["headers"]["Content-Type"] == "application/json"` | 結果が JSON という形式であると示されていることを確かめる |
| `assert json.loads(response["body"]) == {"message": "Hello, Taro!"}` | 結果の本文が `{"message": "Hello, Taro!"}` であることを確かめる |

### `lambda_handler` に何を渡しているか

Lambda は、API Gateway（受付の窓口）からリクエストの情報を受け取る。この情報を「イベント」と呼び、Python の辞書（`{"キー": 値}` の形でデータをまとめたもの）の形をしている。AWS 上では API Gateway が作るが、テストでは AWS を使わないので、同じ形のイベントを自分で作って渡す。この作業を `make_event` という関数が担当している。`make_event` は `test_` で始まらないので、テストとしては実行されず、テストの中から道具として呼ばれる。

### `assert` とは何か

`assert` は、「この条件が成り立つはず」という宣言。

- 条件が成り立てば、何も起きず、次の行に進む。
- 条件が成り立たなければ、そこでテストは失敗になる。

`assert` の行がすべて成り立てば、そのテストは成功になる。

## 8. 実行すると何が起きるか

ターミナル（コマンドを入力する画面）で、プロジェクトのフォルダに移動し、仮想環境に入って実行する。

```bash
cd aws-lambda-minimal
source .venv/bin/activate
pytest
```

| コマンド | 何をしているか |
|---|---|
| `cd aws-lambda-minimal` | プロジェクトのフォルダに移動する |
| `source .venv/bin/activate` | 仮想環境に入る。入ると、画面の行の先頭に `(.venv)` と出る。pytest は、この中にインストールされている |
| `pytest` | テストを探して、すべて実行する |

`pytest` を実行すると、次の順で処理が進む。

1. テストを探す（次の節で説明する）。
2. 見つかったテストを、1 つずつ実行する。
3. 成功と失敗の数をまとめて表示する。

## 9. どのファイルのどの関数が実行されるか

`pytest` を実行すると、実行したフォルダの下を、サブフォルダの中まで探す。そして、次の条件に当てはまるものだけを実行する。

| 対象 | 条件 |
|---|---|
| ファイル | 名前が `test_` で始まる `.py` ファイル（`test_*.py`）、または `_test.py` で終わる `.py` ファイル（`*_test.py`） |
| 関数 | 名前が `test_` で始まる |

このサンプルのフォルダに当てはめると、次のとおり。

| フォルダ | 中身 | 実行されるか |
|---|---|---|
| `tests` | `test_app.py` | 実行される。`test_` で始まる関数 4 つがテストになる |
| `src` | `app.py` | 実行されない。ファイル名が `test_` で始まらない |
| `docs` | `.md` ファイルだけ | 実行されない。`.py` ファイルがない |
| `private` | 条件に当てはまるファイルなし | 実行されない |

補足を 3 つ書く。

- **`tests` フォルダだけが対象、という決まりではない。** 名前が `test_*.py` のファイルであれば、`docs` や `private` に置いても実行される。テストを `tests` フォルダにまとめているのは、このサンプルの置き方。
- **`src/app.py` の中に `def test_...` と書いても実行されない。** ファイル名の条件に当てはまらないため。
- **探し方を変える設定ファイル（`pytest.ini`、`pyproject.toml` など）は、このサンプルにない。** pytest の標準の決まりのまま動いている。

## 10. 結果の見方

### すべて成功したとき

```
....                                                                     [100%]
4 passed in 0.01s
```

| 表示 | 意味 |
|---|---|
| `.`（ドット） | テスト 1 つが成功した（4 つ並んでいるので、4 つ成功） |
| `4 passed` | 4 つのテストが成功した |
| `in 0.01s` | かかった時間（0.01 秒） |

テストの名前を 1 つずつ表示したいときは、`pytest -v` で実行する。

### 失敗したとき

`test_with_name` の期待値を、`Hello, Taro!` から `Hello, Jiro!` に書き換えて、わざと失敗させたときの表示。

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
| `F` | テスト 1 つが失敗した（`F...` は、1 つ目が失敗で、残りの 3 つが成功） |
| `____ test_with_name ____` | 失敗したテストの名前 |
| `>` が付いた行 | 成り立たなかった `assert` の行 |
| `E` が付いた行 | 何が食い違ったか。左が実際の値（`Hello, Taro!`）、右が期待した値（`Hello, Jiro!`） |
| `tests/test_app.py:31` | 失敗した場所。ファイル名と、その何行目か |
| `1 failed, 3 passed` | 失敗が 1 つ、成功が 3 つ |

失敗の原因は、次の 2 つのどちらか。

- テスト対象のプログラム（`src/app.py`）が間違っている。
- テストの期待値が間違っている。

`E` の行に出る、実際の値と期待した値を見比べて、どちらの間違いかを判断する。

## 11. 実行する範囲を決める

`pytest` だけだと、見つかったテストがすべて実行される。範囲を決めたいときは、あとに指定を足す。

| コマンド | 実行されるテスト |
|---|---|
| `pytest` | 見つかったものすべて |
| `pytest tests/test_app.py` | このファイルの中のテストだけ |
| `pytest tests/test_app.py::test_with_name` | `test_with_name` という 1 つだけ |
| `pytest -k japanese` | 名前に `japanese` を含むテストだけ |
| `pytest -v` | すべて実行し、テストの名前を 1 つずつ表示する |

## 12. テストを足す

`tests/test_app.py` に、`test_` で始まる関数を書き足す。登録の作業はなく、次に `pytest` を実行したときに、自動で実行される。

たとえば、`A&B` という名前を渡したときの確認は、次のように書ける。

```python
def test_with_symbol_name():
    response = lambda_handler(make_event({"name": "A&B"}), None)

    assert json.loads(response["body"]) == {"message": "Hello, A&B!"}
```

関数の名前の先頭に `test_` が付いていないと、書いてあっても実行されない。テストを書いたのに結果の数が増えていないときは、関数の名前の先頭を見る。

## 13. このサンプルで pytest を使う場面

| 場面 | 使い方 |
|---|---|
| デプロイの前（手順書 6 章） | `pytest` で、プログラムが動くことを確かめてから、デプロイに進む |
| コードを変えたあと（手順書 9 章） | `pytest` で、変更でほかの動きを壊していないことを確かめてから、再デプロイする |

## 関連

- 手順: [getting-started.md](getting-started.md) の 6 章（ローカルでのテスト）と 9 章（コードを変更して再デプロイする）
- 用語と仕組み: [aws-study-notes.md](aws-study-notes.md)
- 公式ドキュメント: [pytest documentation](https://docs.pytest.org/)

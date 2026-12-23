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

後者の方法に使う開発用ツールが pytest。

お店にたとえると、開店前に、レシピどおりに作れるかを台所で試作して確かめることにあたる（用語集は [aws-study-notes.md](aws-study-notes.md)）。お客さん（インターネット）に出す前に、手元で確かめておく。

## 2. pytest とは何か

Python のテストを、自動で実行してくれる開発用ツール。

| 項目 | 内容 |
|---|---|
| 種類 | Python のテストを実行する開発用ツール。Python に最初から入っているものではなく、あとからインストールする（3〜4 の節で説明する） |
| 使い方 | ターミナルで `pytest` と入力して実行する |
| 何をテストするか | `src/app.py` の `lambda_handler`（リクエストが来るたびに Lambda が呼び出す関数） |
| AWS への接続 | しない。手元の Mac の中だけで動く |

「関数」は、名前を付けた処理のまとまり。Python では `def 名前():` の形で書く。

## 3. .venv（仮想環境）とは

このサンプル専用の、Python でインストールしたものの置き場。「仮想環境」と呼ぶ。

| 項目 | 内容 |
|---|---|
| 実体 | プロジェクトのフォルダの中にできる `.venv` というフォルダ |
| 作り方 | `python3.14 -m venv .venv`（手順書の 6 章） |
| 役割 | インストール先。ここにインストールすると、Mac 全体の Python に、インストールしたものが混ざらない |
| 入り方 | `source .venv/bin/activate`。入ると、画面の行の先頭に `(.venv)` と出る |
| 出方 | `deactivate` |
| Git での扱い | `.gitignore` に書いてあり、GitHub には載せない（`requirements-dev.txt` があれば、いつでも作り直せるため） |

`.venv` は、「このサンプル用の置き場」にあたる。pytest はこの置き場の中にインストールする。置き場に入った状態（`source .venv/bin/activate` の後）でないと、`pytest` と打っても、見つからないというエラーになる。

## 4. pytest をインストールするコマンド

`requirements-dev.txt`（インストールする開発用ツールを書いたファイル。[requirements_requirements-dev.md](requirements_requirements-dev.md) で説明している）と `.venv` が揃ったら、次のコマンドで pytest をインストールする。

```bash
pip install -r requirements-dev.txt
```

| 部分 | 意味 |
|---|---|
| `pip` | Python のパッケージ（ライブラリや開発用ツール）をインストールするコマンド |
| `install` | インストールする |
| `-r` | 「あとに書いたファイルを読んで」という指定（`-r` は requirement、必要なもの） |
| `requirements-dev.txt` | 読むファイル（インストールしたい開発用ツールの一覧表） |

実行すると、`pip` が `requirements-dev.txt` を読み、書かれている開発用ツール（pytest）をインターネットから取り寄せて、`.venv` の中にインストールする。

インストールから使うまでの流れをまとめると、次のとおり。

| 順番 | コマンド | 結果 |
|---|---|---|
| 1 | `python3.14 -m venv .venv` | 置き場（`.venv`）ができる |
| 2 | `source .venv/bin/activate` | 置き場に入る |
| 3 | `pip install -r requirements-dev.txt` | 一覧表のとおりに、置き場へ pytest がインストールされる |
| 4 | `pytest` | インストールした pytest を使う |

1〜3 は最初の 1 回でよい。2 回目からは、2 の `activate` のあと、4 を実行する（ターミナルを開き直したときは、2 をやり直す）。

## 5. このサンプルのテスト

pytest のテストは、特別なものではなく、普通の Python の関数。名前の付け方に決まりがあり、名前が `test_*.py` の形のファイルの中の、`test_` で始まる関数が、テストとして扱われる（詳しくは 8 章）。

`tests/test_app.py` には、`test_` で始まる関数が 4 つある。

| テスト（関数の名前） | 確かめていること |
|---|---|
| `test_with_name` | `name=Taro` を渡すと `Hello, Taro!` が返る |
| `test_without_name` | `name` を渡さないと `Hello, World!` が返る |
| `test_with_empty_name` | `name` が空（何も入っていない）でも `Hello, World!` が返る |
| `test_with_japanese_name` | `name=太郎` を渡すと `Hello, 太郎!` が返る |

## 6. テストの中身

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

Lambda は、API Gateway（受付の窓口）からリクエストの情報を受け取る。この情報を「イベント」と呼び、Python の辞書（`{"キー": 値}` の形でデータをまとめたもの）の形をしている。AWS 上では API Gateway が作るが、テストでは AWS を使わないので、同じ形のイベントを自分で作って渡す。この作業を `make_event` という関数が担当している。`make_event` は `test_` で始まらないので、テストとしては実行されず、テストの中から補助として呼ばれる。

### `assert` とは何か

`assert` は、「この条件が成り立つはず」という宣言。

- 条件が成り立てば、何も起きず、次の行に進む。
- 条件が成り立たなければ、そこでテストは失敗になる。

`assert` の行がすべて成り立てば、そのテストは成功になる。

## 7. pytest を実行する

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

### `pytest` と打つと起きること

`pytest` と打って Enter を押すと、次の順で処理が進む。

| 順 | 何が起きるか |
|---|---|
| 1 | `pytest` が起動する。`.venv` の Python（3.14）で動く |
| 2 | 実行したフォルダの下から、名前が `test_*.py` の形のファイルを見つけ、その中から、名前が `test_` で始まる関数を集める（8 章）。集めた関数 1 つが、テスト 1 つになる。集めた数を `collected 4 items` と表示する |
| 3 | 集めた関数（テスト）を、1 つずつ呼び出す。呼び出された関数の中で `lambda_handler` が呼ばれ、返ってきた結果を `assert` で確かめる |
| 4 | `assert` がすべて成り立てば、その関数は成功（`.`）。1 つでも成り立たなければ、その関数は失敗（`F`）。失敗しても、残りの関数は続けて呼び出される |
| 5 | 最後に、成功と失敗の数、かかった時間を表示して終わる。失敗があれば、その詳細も表示する |

このサンプルでの表示（`collected` の行から後ろ）は、次のとおり。

```
collected 4 items

tests/test_app.py ....                                                   [100%]

============================== 4 passed in 0.00s ===============================
```

| 表示 | 起きたこと（上の表の順） |
|---|---|
| `collected 4 items` | 2. `test_` で始まる関数が 4 つ見つかった |
| `tests/test_app.py ....` | 3, 4. `tests/test_app.py` の 4 つの関数を呼び出し、4 つとも成功（`.` が 4 つ） |
| `4 passed in 0.00s` | 5. 4 つ成功。かかった時間は 0.00 秒 |

### 関数を集めて、実行する仕組み

上の表の 2 と 3 は、次のように進む。

**2. 集める**

1. `tests/test_app.py` を、Python のファイルとして読み込む。読み込むと、ファイルの中身が上から順に実行される。
   - `import` や `from app import lambda_handler` の行が実行され、`src/app.py` が読み込まれる。
   - `def test_with_name():` のような `def` の行は、関数を作るだけで、関数の中身は実行されない。
2. 読み込んだファイルの中にある名前を調べ、`test_` で始まる関数を、一覧にする。このサンプルでは、次の 4 つ。`make_event` は、名前が `test_` で始まらないので、一覧に入らない。
   - `test_with_name`
   - `test_without_name`
   - `test_with_empty_name`
   - `test_with_japanese_name`

**3. 実行する**

一覧の関数を、ファイルに書いてある順（上から下）に、1 つずつ**引数なし**で呼び出す。たとえば、次の呼び出しと同じ。

```python
test_with_name()
```

呼び出した結果は、次のように判断される。

| 呼び出した結果 | 判断 |
|---|---|
| 関数が最後まで動いて、何も起きなかった | 成功（`.`） |
| 関数の途中で、`assert` が成り立たず、エラー（`AssertionError`）が出た | 失敗（`F`） |

考え方を表した簡単な例を示す（実際の pytest の中身ではない）。

```python
import test_app                           # ファイルを読み込む

for 名前 in test_app の中の名前:
    if 名前が "test_" で始まる:
        関数 = test_app の中の、その名前の関数
        try:
            関数()                        # 引数なしで呼び出す
        except AssertionError:
            失敗と記録する
        else:
            成功と記録する
```

### 引数について

- **テストの関数（`test_with_name` など）には、pytest は引数を渡さない。** このサンプルの 4 つの関数は、引数を持たない（`def test_with_name():`）。
- **`lambda_handler` の引数は、テストの関数の中で、自分で渡している。** たとえば、`lambda_handler(make_event({"name": "Taro"}), None)` は、1 つ目の引数 `event` に `make_event(...)` で作ったイベントを、2 つ目の引数 `context` に `None`（何もない、という値）を渡している。
- テストの関数に引数を書くと、pytest は、その名前の「フィクスチャ」を探して渡す。フィクスチャは、テストに渡す材料を用意する関数（12 章）。見つからないと、エラー（`fixture '名前' not found`）になる。このサンプルでは、使っていない。

### 実行したときに起きないこと

- **AWS には接続しない。** `lambda_handler` を、手元の Mac の Python が直接呼び出すだけ。デプロイも、料金も、関係しない。
- **`src/app.py` のファイルは、書き換えない。** 読み込んで、関数を呼び出すだけ。
- **`print` の出力は、表示されない。** `lambda_handler` の中の `print` は、pytest が受け止めて隠す。失敗したテストのときだけ、「Captured stdout call」として表示される。

### 実行したあとに残るもの

- `.pytest_cache` というフォルダができる（前回の失敗したテストの記録など）。`.gitignore` に書いてあるので、GitHub には載らない。
- `__pycache__` というフォルダができる（Python が作る、読み込みを速くするためのファイル）。これも `.gitignore` に書いてある。

### 終了コード

`pytest` は、終わるときに、結果を数字でターミナルに返す。成功のとき（すべてのテストが成功）は `0`、失敗が 1 つでもあれば `1` になる。`echo $?` で確かめられる。GitHub Actions などの自動実行で、「テストが成功したか」を判断するために使われる。

## 8. 実行されるファイルと関数

`pytest` を実行すると、実行したフォルダの下を、サブフォルダの中まで探す。実行されるのは、次の 2 つの条件を両方満たす関数だけ。

1. ファイルの名前が `test_*.py` の形（`*_test.py` の形でもよい）
2. 関数の名前が `test_` で始まる

このサンプルのフォルダに当てはめると、次のとおり。

```
.
├── tests/
│   └── test_app.py                     ← 条件 1 を満たす（ファイル名が test_*.py の形）
│       ├── make_event()                ← 実行されない（条件 2 を満たさない。関数名が test_ で始まらない）
│       ├── test_with_name()            ← 実行される（条件 1 かつ 条件 2）
│       ├── test_without_name()         ← 実行される（条件 1 かつ 条件 2）
│       ├── test_with_empty_name()      ← 実行される（条件 1 かつ 条件 2）
│       └── test_with_japanese_name()   ← 実行される（条件 1 かつ 条件 2）
├── src/
│   └── app.py                          ← 実行されない（条件 1 を満たさない。ファイル名が test_*.py の形ではない）
├── docs/
│   └── *.md                            ← 実行されない（条件 1 を満たさない。.py ファイルがない）
└── private/
    └── *.md                            ← 実行されない（条件 1 を満たさない。.py ファイルがない）
```

### 勘違いしやすい点

| 勘違い | 実際 |
|---|---|
| `tests` フォルダの中だけが対象 | フォルダは決まっていない。実行したフォルダの下を、サブフォルダの中まで探す。`test_*.py` という名前のファイルなら、`docs` や `private` に置いても実行される。テストを `tests` にまとめているのは、このサンプルの置き方 |
| `.py` ファイルの中の `test_` で始まる関数は、すべて実行される | ファイル名も条件に合う必要がある。`src/app.py` や `check_app.py` の中に `def test_...` と書いても、ファイル名が `test_*.py` ではないので、実行されない |
| `test_*.py` の中の関数は、すべて実行される | `test_` で始まる関数だけが実行される。`make_event` のように `test_` で始まらない関数は、テストとして数えられず、テストの中から呼ぶ補助の関数になる |
| `test_` を付け忘れても、テストとして動く | 動かない。エラーにもならず、黙って実行されない。テストを書いたのに `passed` の数が増えないときは、関数の名前の先頭を見る |
| 実運用では、`src` の中にテストを混ぜる | 混ぜない運用が一般的。テストは専用のフォルダ（`tests`）に分ける。このサンプルでは、`sam build` が `src/` の中身をすべて Lambda に送るので、`src/` にテストを置くと、本番に不要なテストのファイルも送られる |

探し方を変える設定ファイル（`pytest.ini`、`pyproject.toml` など）は、このサンプルにない。pytest の標準の決まりのまま動いている。探す場所を `tests` だけにしたいときは、`pytest.ini` に次のように書く。

```ini
[pytest]
testpaths = tests
```

## 9. 結果の見方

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

## 10. 実行する範囲を絞る

`pytest` だけだと、見つかったテストがすべて実行される。範囲を決めたいときは、あとに指定を足す。

| コマンド | 実行されるテスト |
|---|---|
| `pytest` | 見つかったものすべて |
| `pytest tests/test_app.py` | このファイルの中のテストだけ |
| `pytest tests/test_app.py::test_with_name` | `test_with_name` という 1 つだけ |
| `pytest -k japanese` | 名前に `japanese` を含むテストだけ |
| `pytest -v` | すべて実行し、テストの名前を 1 つずつ表示する |

## 11. テストを足す

`tests/test_app.py` に、`test_` で始まる関数を書き足す。登録の作業はなく、次に `pytest` を実行したときに、自動で実行される。

たとえば、`A&B` という名前を渡したときの確認は、次のように書ける。

```python
def test_with_symbol_name():
    response = lambda_handler(make_event({"name": "A&B"}), None)

    assert json.loads(response["body"]) == {"message": "Hello, A&B!"}
```

関数の名前の先頭に `test_` が付いていないと、書いてあっても実行されない。テストを書いたのに結果の数が増えていないときは、関数の名前の先頭を見る。

## 12. フィクスチャ（fixture）とは

テストの関数に渡す「材料」を用意する関数。関数の上に `@pytest.fixture` を付けて作る。テストの関数は、フィクスチャと同じ名前の引数を書くと、その材料を受け取れる。

### 例

このサンプルの `test_with_name` は、中で `make_event({"name": "Taro"})` を呼んで、材料（イベント）を自分で作っている。これをフィクスチャにすると、次のように書ける。

```python
import pytest

@pytest.fixture
def event_taro():                         # 材料を用意する関数（フィクスチャ）
    return make_event({"name": "Taro"})

def test_with_name(event_taro):           # 引数の名前が、フィクスチャの名前と同じ
    response = lambda_handler(event_taro, None)
    ...
```

`test_with_name` を実行するとき、pytest は次の順で動く。

1. 引数 `event_taro` に気づく。
2. `event_taro` という名前のフィクスチャを探して、呼び出す。
3. 返ってきた値を引数に入れて、`test_with_name` を呼び出す。

フィクスチャは、テストごとに 1 回呼び出される。

### 「return だけする、引数なしの関数」ではない

最もよくある形は、値を `return` する関数。ただし、次の 2 点で、それだけではない。

| 点 | 内容 |
|---|---|
| `return` 以外もある | `return` の代わりに `yield` を使うと、テストの前の準備と、テストの後の片付けを、1 つの関数に書ける。`yield` の前がテストの前に、後ろがテストの後に実行される |
| 引数なしとは限らない | フィクスチャも、ほかのフィクスチャを引数で受け取れる |

`yield` を使った例（架空の例）。

```python
@pytest.fixture
def connection():
    conn = open_connection()   # テストの前に実行される（準備）
    yield conn                 # テストに渡す
    conn.close()               # テストの後に実行される（片付け）
```

### 何に使うか

- 複数のテストで使う材料を、1 か所にまとめる。
- テストの前の準備と、テストの後の片付けを、まとめる。

### 最初から用意されているフィクスチャ

自分で作らなくても、名前を引数に書くだけで使える。

| 名前 | 渡されるもの |
|---|---|
| `tmp_path` | そのテスト専用の、一時的なフォルダ |
| `capsys` | `print` の出力を受け取る部品 |

### 置く場所

- テストと同じファイル（`test_*.py`）の中。そのファイルのテストだけが使える。
- `conftest.py` という名前のファイル。同じフォルダ以下の、すべての `test_*.py` が使える。

### このサンプルでは

フィクスチャを使っていない。テストが 4 つだけで、材料の作り方も短い（`make_event(...)`）ので、各テストの中で、直接作っている。

## 13. このサンプルで pytest を使う場面

| 場面 | 使い方 |
|---|---|
| デプロイの前（手順書 6 章） | `pytest` で、プログラムが動くことを確かめてから、デプロイに進む |
| コードを変えたあと（手順書 9 章） | `pytest` で、変更でほかの動きを壊していないことを確かめてから、再デプロイする |

## 関連

- 手順: [getting-started.md](getting-started.md) の 6 章（ローカルでのテスト）と 9 章（コードを変更して再デプロイする）
- `requirements-dev.txt` と `requirements.txt`: [requirements_requirements-dev.md](requirements_requirements-dev.md)
- 用語と仕組み: [aws-study-notes.md](aws-study-notes.md)
- 公式ドキュメント: [pytest documentation](https://docs.pytest.org/)

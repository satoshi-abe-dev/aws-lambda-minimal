# requirements.txt と requirements-dev.txt のメモ

Python のパッケージをインストールするときに使う 2 つのファイル、`requirements.txt` と `requirements-dev.txt` についてまとめたメモ。このサンプルでテストに使っている pytest は、`requirements-dev.txt` に書いてある。

「パッケージ」は、他の人が作って公開している、Python のコードの部品。`requests`（外部の Web API を呼び出す）、`pandas`（表のデータを処理する）、`pytest`（テストを実行する）は、それぞれ 1 つのパッケージ。Python に最初から入っているもの以外は、使う前にインストールする。

どちらも、インストールするパッケージの名前を並べた一覧表。一覧表にしておくと、パッケージをまとめてインストールできる。`pip install pytest` のように 1 つずつ打つこともできるが、一覧表があれば、別の Mac でも同じコマンド 1 つで、同じパッケージがインストールされる。パッケージが増えても、同じコマンドで済む。

## requirements.txt とは

プログラムのコードから `import` して使うパッケージ（ライブラリ）の名前を、1 行に 1 つずつ書いたファイル。Lambda はこのパッケージがないと動かないので、本番に送る。

たとえば、コードに `import requests`（外部の Web API を呼び出すパッケージ）と `import pandas`（表のデータを処理するパッケージ）と書くプログラムでは、次のように書く。

```
requests
pandas
```

| 項目 | 内容 |
|---|---|
| 種類 | ただのテキストファイル（拡張子が `.txt`） |
| 書き方 | パッケージの名前を、1 行に 1 つずつ書く。パッケージが増えたら、行を足す |
| 書くパッケージ | コードから `import` して使うパッケージ（ライブラリ）。プログラムが動くのに必要なので、本番でも使う |
| 置く場所 | `src/requirements.txt`（`template.yaml` の `CodeUri: src/` で指定したフォルダの中） |
| インストールするコマンド | `sam build`（Lambda に送るパッケージをインストールする）、または自分で実行する `pip install -r requirements.txt`（手元の Mac にパッケージをインストールする） |
| 名前の決まり | `sam build` が読む名前は `requirements.txt`。ほかの名前では読まれない |
| 名前の意味 | `requirements` は「必要なもの」 |
| AWS に送られるか | 送られる。`sam build` が、書かれたパッケージをインストールし、コードと一緒にまとめて Lambda に送る |
| このサンプルにあるか | ない。`src/app.py` が、Python に最初から入っている `json` しか使っておらず、追加でインストールするパッケージがないため |

### いつ使うか

`requirements.txt` は、ただの一覧表で、プログラムとして実行されない。使われるのは、`sam build` を実行したときと、`pip install -r requirements.txt` を実行したとき。どちらのコマンドも、ファイルに書かれたパッケージをインストールする。

| 場面 | 使われるか |
|---|---|
| `sam build` を実行したとき | 使われる。書かれたパッケージが、コードと一緒に Lambda に送る分としてインストールされる |
| `pip install -r requirements.txt` を実行したとき | 使われる。書かれたパッケージが、手元の Mac（`.venv`）にインストールされる |
| `pytest` を実行したとき | 使われない。インストール済みのパッケージが動くだけ |
| `sam deploy` を実行したとき | 使われない。`sam build` が作った結果を、AWS に送るだけ |

### インストールする

```bash
pip install -r requirements.txt
```

- Lambda のために、自分で `pip install` を実行する必要はない。`sam build` が代わりに実行する。
- 手元の Mac で `src/app.py` を動かして確かめたいときは、同じパッケージが Mac にも要る。その場合は、自分で上のコマンドを実行する。
- 実行するのは、`.venv` を作った直後の 1 回。次の場合は、もう一度実行する。
  - `.venv` を作り直したとき
  - 別の Mac で環境を作るとき
  - `requirements.txt` にパッケージを足したとき
- このサンプルには `requirements.txt` がない。パッケージが増えたときに、`src/requirements.txt` を作ってパッケージの名前を書き、`sam build` を実行する。

## requirements-dev.txt とは

開発の作業のために、手元の Mac で実行するパッケージ（開発用のツール）の名前を、1 行に 1 つずつ書いたファイル。リポジトリの一番上にある。プログラムのコードからは `import` しない。このサンプルでは、テストを実行する pytest を書いてある。pytest は Python に最初から入っていないため、使う前にインストールする。

中身は、次の 1 行だけ。

```
pytest
```

| 項目 | 内容 |
|---|---|
| 種類 | ただのテキストファイル（拡張子が `.txt`） |
| 書き方 | パッケージの名前を、1 行に 1 つずつ書く。パッケージが増えたら、行を足す |
| 書くパッケージ | 開発の作業のために、コマンドとして実行するパッケージ（開発用のツール）。テストの実行（`pytest`）、コードの整形（`black`）、書き方の点検（`flake8`）など。プログラムは `import` しないので、本番では使わない |
| 置く場所 | リポジトリの一番上（`src/` の外） |
| インストールするコマンド | `pip install -r requirements-dev.txt`（自分で実行する。手元の Mac にパッケージをインストールする） |
| 名前の決まり | ない。`-dev` は、慣習で付けている |
| 名前の意味 | `requirements` は「必要なもの」、`dev` は「開発用」（development）。開発用は、プログラムを作る間だけ手元で使うという意味 |
| AWS に送られるか | 送られない。Lambda は `src/` の中身だけを受け取るため、pytest は AWS に入らない |
| このサンプルにあるか | ある。中身は `pytest` の 1 行だけ |

### いつ使うか

`requirements-dev.txt` は、ただの一覧表で、プログラムとして実行されない。使われるのは、`pip install -r requirements-dev.txt` を実行したときだけ。このコマンドが、ファイルに書かれたパッケージをインストールする。

| 場面 | 使われるか |
|---|---|
| `sam build` を実行したとき | 使われない。SAM が見るのは `src/` の中だけで、このファイルは `src/` の外にある |
| `pip install -r requirements-dev.txt` を実行したとき | 使われる。書かれたパッケージ（pytest）が、手元の Mac（`.venv`）にインストールされる |
| `pytest` を実行したとき | 使われない。インストール済みの pytest が動くだけ |
| `sam deploy` を実行したとき | 使われない。`sam build` が作った結果を、AWS に送るだけ |

### インストールする

```bash
pip install -r requirements-dev.txt
```

- 自分で実行する。`sam build` は代わりに実行しない。
- 実行するのは、`.venv` を作った直後の 1 回。pytest は `.venv` に残るので、2 回目以降は実行しない。次の場合は、もう一度実行する。
  - `.venv` を作り直したとき
  - 別の Mac で環境を作るとき
  - `requirements-dev.txt` にパッケージを足したとき
- 2 つのファイルをまとめてインストールするときは、`-r` を並べて書く。

  ```bash
  pip install -r requirements.txt -r requirements-dev.txt
  ```

## 2 つの違い

どちらも、インストールするパッケージを 1 行に 1 つずつ書いたファイル。違いは、そのパッケージを使う場所にある。

| ファイル | 書くパッケージ | 具体例 | 使う場所 | このサンプルにあるか |
|---|---|---|---|---|
| `requirements.txt` | コードから `import` して使うパッケージ（ライブラリ） | `requests`（外部の Web API を呼び出す）、`pandas`（表のデータを処理する） | 本番（このサンプルでは AWS 上の Lambda） | ない |
| `requirements-dev.txt` | 開発の作業のために、コマンドとして実行するパッケージ（開発用のツール） | `pytest`（テストを実行する）、`black`（コードの見た目を整える）、`flake8`（コードの書き方の間違いを見つける） | 手元の Mac | ある（pytest の 1 行） |

ファイル名の決まりは、片方だけにある。`sam build` が読む名前は、`src/` に置いた `requirements.txt` と決まっている。`requirements-dev.txt` の名前は自由で、`pip install -r` に渡せば、どの名前でも読める。

## 関連

- pytest の仕組みと使い方、`.venv` と `pip install -r` の説明: [pytest.md](pytest.md)
- 手順: [getting-started.md](getting-started.md) の 6 章（ローカルでのテスト）

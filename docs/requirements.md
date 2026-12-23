# requirements.txt と requirements-dev.txt のメモ

Python の道具（パッケージ）をインストールするときに使う 2 つのファイル、`requirements.txt` と `requirements-dev.txt` についてまとめたメモ。このサンプルでテストに使っている pytest は、`requirements-dev.txt` に書いてある。

どちらも、インストールする道具の名前を並べた一覧表。一覧表にしておくと、道具をまとめてインストールできる。`pip install pytest` のように 1 つずつ打つこともできるが、一覧表があれば、別の Mac でも同じコマンド 1 つで、同じ道具がインストールされる。道具が増えても、同じコマンドで済む。

## requirements.txt とは

プログラムが動くのに必要な道具（パッケージ）の名前を、1 行に 1 つずつ書いたファイル。Python のプログラムを作るときの、広く使われている決まった名前。

たとえば、Lambda のコードが `requests`（外部の Web API を呼び出す道具）と `pandas`（表のデータを処理する道具）を使うときは、次のように書く。

```
requests
pandas
```

| 項目 | 内容 |
|---|---|
| 種類 | ただのテキストファイル（拡張子が `.txt`） |
| 書き方 | 道具の名前を、1 行に 1 つずつ書く。道具が増えたら、行を足す |
| 書く道具 | プログラムが動くのに必要な道具。本番でも使うもの |
| 置く場所 | `src/requirements.txt`（`template.yaml` の `CodeUri: src/` で指定したフォルダの中） |
| インストールするコマンド | `sam build`（Lambda に送る道具をインストールする）、または自分で実行する `pip install -r requirements.txt`（手元の Mac に道具をインストールする） |
| 名前の決まり | `sam build` が読む名前は `requirements.txt`。ほかの名前では読まれない |
| 名前の意味 | `requirements` は「必要なもの」 |
| AWS に送られるか | 送られる。`sam build` が、書かれた道具をインストールし、コードと一緒にまとめて Lambda に送る |
| このサンプルにあるか | ない。`src/app.py` が、Python に最初から入っている `json` しか使っておらず、追加でインストールする道具がないため |

### いつ使うか

`requirements.txt` は、ただの一覧表で、プログラムとして実行されない。使われるのは、`sam build` を実行したときと、`pip install -r requirements.txt` を実行したとき。どちらのコマンドも、ファイルに書かれた道具をインストールする。

| 場面 | 使われるか |
|---|---|
| `sam build` を実行したとき | 使われる。書かれた道具が、コードと一緒に Lambda に送る分としてインストールされる |
| `pip install -r requirements.txt` を実行したとき | 使われる。書かれた道具が、手元の Mac（`.venv`）にインストールされる |
| `pytest` を実行したとき | 使われない。インストール済みの道具が動くだけ |
| `sam deploy` を実行したとき | 使われない。`sam build` が作った結果を、AWS に送るだけ |

### インストールする

```bash
pip install -r requirements.txt
```

- Lambda のために、自分で `pip install` を実行する必要はない。`sam build` が代わりに実行する。
- 手元の Mac で `src/app.py` を動かして確かめたいときは、同じ道具が Mac にも要る。その場合は、自分で上のコマンドを実行する。
- 実行するのは、`.venv` を作った直後の 1 回。次の場合は、もう一度実行する。
  - `.venv` を作り直したとき
  - 別の Mac で環境を作るとき
  - `requirements.txt` に道具を足したとき
- このサンプルには `requirements.txt` がない。道具が増えたときに、`src/requirements.txt` を作って道具の名前を書き、`sam build` を実行する。

## requirements-dev.txt とは

開発中だけ使う道具（パッケージ）の名前を、1 行に 1 つずつ書いたファイル。リポジトリの一番上にある。このサンプルでは、テストに使う pytest を書いてある。pytest は Python に最初から入っていないため、使う前にインストールする。

中身は、次の 1 行だけ。

```
pytest
```

| 項目 | 内容 |
|---|---|
| 種類 | ただのテキストファイル（拡張子が `.txt`） |
| 書き方 | 道具の名前を、1 行に 1 つずつ書く。道具が増えたら、行を足す |
| 書く道具 | 開発中だけ使う道具（テストなど）。本番では使わない |
| 置く場所 | リポジトリの一番上（`src/` の外） |
| インストールするコマンド | `pip install -r requirements-dev.txt`（自分で実行する。手元の Mac に道具をインストールする） |
| 名前の決まり | ない。`-dev` は、慣習で付けている |
| 名前の意味 | `requirements` は「必要なもの」、`dev` は「開発用」（development）。開発用は、プログラムを作る間だけ手元で使うという意味 |
| AWS に送られるか | 送られない。Lambda は `src/` の中身だけを受け取るため、pytest は AWS に入らない |
| このサンプルにあるか | ある。中身は `pytest` の 1 行だけ |

### いつ使うか

`requirements-dev.txt` は、ただの一覧表で、プログラムとして実行されない。使われるのは、`pip install -r requirements-dev.txt` を実行したときだけ。このコマンドが、ファイルに書かれた道具をインストールする。

| 場面 | 使われるか |
|---|---|
| `sam build` を実行したとき | 使われない。SAM が見るのは `src/` の中だけで、このファイルは `src/` の外にある |
| `pip install -r requirements-dev.txt` を実行したとき | 使われる。書かれた道具（pytest）が、手元の Mac（`.venv`）にインストールされる |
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
  - `requirements-dev.txt` に道具を足したとき
- 2 つのファイルをまとめてインストールするときは、`-r` を並べて書く。

  ```bash
  pip install -r requirements.txt -r requirements-dev.txt
  ```

## 2 つの違い

どちらも、インストールする道具を 1 行に 1 つずつ書いたファイル。違いは、その道具を使う場所にある。

| ファイル | 書く道具 | 具体例 | 使う場所 | このサンプルにあるか |
|---|---|---|---|---|
| `requirements.txt` | プログラムが動くのに必要な道具 | `requests`（外部の Web API を呼び出す）、`pandas`（表のデータを処理する） | 本番（このサンプルでは AWS 上の Lambda） | ない |
| `requirements-dev.txt` | 開発中だけ使う道具 | `pytest`（テストを実行する）、`black`（コードの見た目を整える）、`flake8`（コードの書き方の間違いを見つける） | 手元の Mac | ある（pytest の 1 行） |

ファイル名の決まりは、片方だけにある。`sam build` が読む名前は、`src/` に置いた `requirements.txt` と決まっている。`requirements-dev.txt` の名前は自由で、`pip install -r` に渡せば、どの名前でも読める。

## 関連

- pytest の仕組みと使い方、`.venv` と `pip install -r` の説明: [pytest.md](pytest.md)
- 手順: [getting-started.md](getting-started.md) の 6 章（ローカルでのテスト）

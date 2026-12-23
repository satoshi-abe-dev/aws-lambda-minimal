# requirements.txt と requirements-dev.txt のメモ

Python でインストールするものの一覧を書く 2 つのファイル、`requirements.txt` と `requirements-dev.txt` についてまとめたメモ。このサンプルでテストに使っている pytest は、`requirements-dev.txt` に書いてある。

前半は、`pip` だけを使う場合の基本的な説明。AWS SAM を使った場合の扱いは、後半の「SAM を使った場合」にまとめてある。

## 言葉の整理

`pip` でインストールするものを、まとめて「パッケージ」と呼ぶ。パッケージには、使い方で 2 種類ある。

| 呼び方 | 何か | 使い方 | 例 | 書くファイル |
|---|---|---|---|---|
| ライブラリ | プログラムの部品 | コードに `import requests` のように書いて、コードの中から呼び出す | `requests`（外部の Web API を呼び出す）、`pandas`（表のデータを処理する） | `requirements.txt` |
| 開発用ツール | 開発の作業をするためのコマンド | ターミナルで `pytest` のように実行する。コードからは `import` しない | `pytest`（テストを実行する）、`black`（コードの見た目を整える）、`flake8`（コードの書き方の間違いを見つける） | `requirements-dev.txt` |

以降の説明では、「ライブラリ」と「開発用ツール」を区別して書く。「パッケージ」は、この 2 つをまとめて指すときだけ使う。

Python に最初から入っているもの（`json` など）以外は、使う前にインストールする。

どちらのファイルも、インストールするものの名前を 1 行に 1 つずつ並べた一覧表。一覧表にしておくと、まとめてインストールできる。`pip install pytest` のように 1 つずつ打つこともできるが、一覧表があれば、別の Mac でも同じコマンド 1 つで、同じものがインストールされる。増えても、同じコマンドで済む。

## requirements.txt とは

プログラムのコードから `import` して使う「ライブラリ」の名前を、1 行に 1 つずつ書いたファイル。プログラムが動くのに必要なので、本番でも使う。

たとえば、コードに `import requests` と `import pandas` と書くプログラムでは、次のように書く。

```
requests
pandas
```

| 項目 | 内容 |
|---|---|
| 種類 | ただのテキストファイル（拡張子が `.txt`） |
| 書き方 | 名前を、1 行に 1 つずつ書く。増えたら、行を足す |
| 書くもの | ライブラリ |
| インストールするコマンド | `pip install -r requirements.txt`（自分で実行する） |
| 名前の意味 | `requirements` は「必要なもの」 |
| このサンプルにあるか | ない。`src/app.py` が、Python に最初から入っている `json` しか使っておらず、追加でインストールするライブラリがないため |

### いつ使うか

`requirements.txt` は、ただの一覧表で、プログラムとして実行されない。使われるのは、`pip install -r requirements.txt` を実行したときだけ。このコマンドが、ファイルに書かれたライブラリをインストールする。

| 場面 | 使われるか |
|---|---|
| `pip install -r requirements.txt` を実行したとき | 使われる。書かれたライブラリが、手元の Mac（`.venv`）にインストールされる |
| `pytest` を実行したとき | 使われない。インストール済みの pytest が動くだけ |

### インストールする

```bash
pip install -r requirements.txt
```

実行するのは、`.venv` を作った直後の 1 回。次の場合は、もう一度実行する。

- `.venv` を作り直したとき
- 別の Mac で環境を作るとき
- `requirements.txt` にライブラリを足したとき

## requirements-dev.txt とは

開発の作業のために、手元の Mac で実行する「開発用ツール」の名前を、1 行に 1 つずつ書いたファイル。リポジトリの一番上にある。プログラムのコードからは `import` しない。このサンプルでは、テストを実行する pytest を書いてある。

中身は、次の 1 行だけ。

```
pytest
```

| 項目 | 内容 |
|---|---|
| 種類 | ただのテキストファイル（拡張子が `.txt`） |
| 書き方 | 名前を、1 行に 1 つずつ書く。増えたら、行を足す |
| 書くもの | 開発用ツール |
| インストールするコマンド | `pip install -r requirements-dev.txt`（自分で実行する） |
| 名前の意味 | `requirements` は「必要なもの」、`dev` は「開発用」（development）。開発用は、プログラムを作る間だけ手元で使うという意味 |
| このサンプルにあるか | ある。中身は `pytest` の 1 行だけ |

### いつ使うか

`requirements-dev.txt` は、ただの一覧表で、プログラムとして実行されない。使われるのは、`pip install -r requirements-dev.txt` を実行したときだけ。このコマンドが、ファイルに書かれた開発用ツールをインストールする。

| 場面 | 使われるか |
|---|---|
| `pip install -r requirements-dev.txt` を実行したとき | 使われる。書かれた開発用ツール（pytest）が、手元の Mac（`.venv`）にインストールされる |
| `pytest` を実行したとき | 使われない。インストール済みの pytest が動くだけ |

### インストールする

```bash
pip install -r requirements-dev.txt
```

実行するのは、`.venv` を作った直後の 1 回。pytest は `.venv` に残るので、2 回目以降は実行しない。次の場合は、もう一度実行する。

- `.venv` を作り直したとき
- 別の Mac で環境を作るとき
- `requirements-dev.txt` に開発用ツールを足したとき

## 2 つの違い

| | `requirements.txt` | `requirements-dev.txt` |
|---|---|---|
| 書くもの | ライブラリ | 開発用ツール |
| 使い方 | コードから `import` する | ターミナルでコマンドとして実行する |
| 具体例 | `requests`、`pandas` | `pytest`、`black`、`flake8` |
| 使う場所 | 本番（このサンプルでは AWS 上の Lambda） | 手元の Mac |
| このサンプルにあるか | ない | ある（pytest の 1 行） |

### 2 つをまとめてインストールする

`-r` を並べて書く。

```bash
pip install -r requirements.txt -r requirements-dev.txt
```

## ファイル名について

`pip install -r` は、`-r` の後ろに書いたファイルを読む。`pip` の側には、ファイル名の決まりがない。`requirements.txt` も `requirements-dev.txt` も、慣習で付けた名前で、`dev-tools.txt` のような名前でも、`pip install -r dev-tools.txt` で読める。

## SAM を使った場合

SAM（Serverless Application Model）は、CloudFormation のテンプレートを Lambda 向けに短く書け、ビルドからデプロイまでをコマンドでまとめて行える道具で、リソースを実際に作るのは CloudFormation。このサンプルでは、`sam build`（コードをデプロイ用にまとめる）と `sam deploy`（AWS に送って作る）を使う。詳しい説明は [aws-study-notes.md](aws-study-notes.md) にある。

SAM を使うと、2 つのファイルの扱いが、次のように変わる。

### requirements.txt

| 項目 | 内容 |
|---|---|
| 置く場所 | `src/requirements.txt`（`template.yaml` の `CodeUri: src/` で指定したフォルダの中） |
| 読むコマンド | `sam build` |
| 名前の決まり | `sam build` が読む名前は `requirements.txt`。ほかの名前では読まれない |
| AWS に送られるか | 送られる。`sam build` が、書かれたライブラリをインストールし、コードと一緒にまとめて Lambda に送る |

- Lambda のために、自分で `pip install` を実行する必要はない。`sam build` が代わりに実行する。
- 手元の Mac で `src/app.py` を動かして確かめたいときは、同じライブラリが Mac にも要る。その場合は、自分で `pip install -r requirements.txt` を実行する。
- このサンプルには `requirements.txt` がない。ライブラリが増えたときに、`src/requirements.txt` を作ってライブラリの名前を書き、`sam build` を実行する。

### requirements-dev.txt

| 項目 | 内容 |
|---|---|
| 置く場所 | リポジトリの一番上（`src/` の外） |
| 読むコマンド | なし。`sam build` は読まない |
| 名前の決まり | ない。`-dev` は、慣習で付けている |
| AWS に送られるか | 送られない。SAM が見るのは `src/` の中だけで、このファイルは `src/` の外にあるため、pytest は AWS に入らない |

自分で `pip install -r requirements-dev.txt` を実行する。`sam build` は代わりに実行しない。

### SAM のコマンドで使われるか

| 場面 | `requirements.txt` | `requirements-dev.txt` |
|---|---|---|
| `sam build` を実行したとき | 使われる。書かれたライブラリが、コードと一緒に Lambda に送る分としてインストールされる | 使われない |
| `sam deploy` を実行したとき | 使われない。`sam build` が作った結果を、AWS に送るだけ | 使われない |

## 関連

- pytest の仕組みと使い方、`.venv` と `pip install -r` の説明: [pytest.md](pytest.md)
- 手順: [getting-started.md](getting-started.md) の 6 章（ローカルでのテスト）

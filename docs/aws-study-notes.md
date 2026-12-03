# 仕組みの説明：お店にたとえると

このサンプルで使う AWS のサービスと用語、手順書（[getting-started.md](getting-started.md)）のコマンドが何をしているかを、お店にたとえて説明するまとめノート。手順は手順書にあり、この文書には言葉の意味と仕組みを書く。

## 1. 登場人物

| 登場するもの | お店でいうと | 役割 |
|---|---|---|
| Lambda | 料理人 | 注文が来たときだけ働く。働いた分だけ料金がかかり、注文がなければ料金はかからない |
| `src/app.py` | レシピ | 料理人（Lambda）が何を作るか。このサンプルでは「名前を受け取って挨拶を返す」 |
| API Gateway | 受付の窓口 | インターネットから来た注文を受け付けて、料理人（Lambda）に渡す。正式な名前は Amazon API Gateway で、AWS のサービスの 1 つ。デプロイ（4 章）で作られる URL は、この窓口の住所 |
| CloudWatch Logs | 業務日誌 | 料理人（Lambda）がいつ何をしたかの記録。`template.yaml` で 7 日たつと消える設定にしている |
| IAM ロール | 社員証 | 料理人（Lambda）が日誌に書き込むための許可証。SAM（4 章）が自動で作る |

この文書で「料理人」と書くときは、特に断りがなければ Lambda を指す。EC2 の説明に出てくる料理人は、Lambda ではなく自分で雇うもの（後述）。

### AWS とサービスの関係

AWS は、Amazon のクラウドサービス全体の名前。その中に、用途ごとのサービスが並んでいる。Lambda も、API Gateway も、次に出てくる EC2 も、AWS の中のサービスの 1 つ。AWS 自体が EC2 というわけではない。

```
AWS（クラウド全体）
├─ ECS             コンテナを管理する
│                  （コンテナを動かす場所は、EC2、Fargate、
│                  　ECS Managed Instances、External の 4 つ。
│                  　広く使われているのは EC2 と Fargate）
├─ ECR             コンテナイメージを保管する
│                  （ECS、コンテナ版の Lambda が、ここから取り出して動かす）
├─ EC2             仮想サーバーを借りて、プログラムを動かす
│                  （ECS がコンテナを動かす場所の 1 つ。
│                  　サーバーの世話は自分で行う）
├─ Fargate         サーバーを借りずに、コンテナを動かす
│                  （ECS がコンテナを動かす場所の 1 つ。ECR のイメージを使う。
│                  　サーバーの世話は AWS が行う）
├─ Lambda          関数を置くと、呼ばれたときだけ実行する
├─ S3              ファイルを保存する
├─ API Gateway     HTTP リクエストを受け付ける
├─ CloudFormation  リソースをまとめて作る
└─ ……ほか多数
```

この文書で使う言葉を、2 つ先に説明する。

- **リソース**：AWS の上に作る個々のもの。Lambda の関数、S3 のバケット、EC2 のサーバーなど。
- **サーバーの世話**：OS の更新、故障への対応、台数の増減など、サーバーを動かし続けるための作業。

名前が略語のサービスは、次のとおり。

| 名前 | 正式な名前 | 略語の読み方 |
|---|---|---|
| ECS | Amazon Elastic Container Service | **E**lastic **C**ontainer **S**ervice の頭文字 |
| EC2 | Amazon Elastic Compute Cloud | **E**lastic **C**ompute **C**loud の頭文字 E と C が 2 つ並ぶ |
| ECR | Amazon Elastic Container Registry | **E**lastic **C**ontainer **R**egistry の頭文字。Registry は「登録簿、保管所」の意味で、コンテナイメージの置き場を指す |
| S3 | Amazon Simple Storage Service | **S**imple **S**torage **S**ervice の頭文字 S が 3 つ並ぶ。「3」は番号ではない |

Lambda、Fargate、API Gateway、CloudFormation は略語ではなく、そのままの名前。

Azure（Microsoft のクラウド全体の名前）も同じ作りで、中にサービスがある。EC2 に当たるサービスは Azure Virtual Machines、Lambda に当たるサービスは Azure Functions。

### 「サーバーの管理が要らない」の意味

プログラムを動かすには、それを実行するコンピュータ（サーバー）が要る。Lambda は AWS が提供するサービスの 1 つで、サーバーの用意と世話は Lambda が行う。Lambda 上で動かすために利用者が用意するのは、コード（`src/app.py`）と設定（`template.yaml`）の 2 つ。リポジトリにはほかに、`samconfig.toml`（`sam deploy` の設定の保存）と `requirements-dev.txt`（手元のテストに使う pytest の一覧）があるが、どちらも手元での作業のためのファイルで、Lambda 上では使われない。

同じプログラムを動かす方法として、EC2（Elastic Compute Cloud、仮想サーバーを借りるサービス）を自分で設定して使う場合と、Lambda を使う場合を並べて比べる。表の各行は作業の内容で、EC2 の列は自分で行う作業、Lambda の列はその作業を Lambda が行うことを表す。

| 作業 | EC2（サーバーを借りる） | Lambda |
|---|---|---|
| 性能と台数 | どの性能のサーバーを何台借りるかを決める | 決めない。メモリの量（`template.yaml` の `MemorySize`）だけを指定する |
| OS | Linux などを入れ、セキュリティ更新を当て続ける | Lambda が用意し、更新する |
| Python | 自分で入れ、更新する | `template.yaml` の `Runtime: python3.14` で指定すると、Lambda が用意する |
| プログラムの起動 | 起動しておき、止まったら起動し直す仕組みを作る | リクエストが来たときに Lambda が実行環境を用意し、`lambda_handler` を呼ぶ |
| アクセスの増減 | 混んだら台数を増やし、空いたら減らす | 同時に来たリクエストの数に合わせて、Lambda が実行環境を増やす |
| 故障 | 壊れたサーバーから別のサーバーに移す | Lambda が対応する |
| 料金 | 起動している間はずっとかかる（アクセスがなくてもかかる） | 実行した回数と時間の分だけかかる |

上の表の EC2 の列は、画面をクリックして 1 つずつ設定するという意味の手動ではない。作業を自動にする道具は、Lambda の前からあった。

| 作業 | 当時あった道具 |
|---|---|
| 台数の増減 | Auto Scaling（負荷に合わせてサーバーの台数を自動で増減する） |
| サーバーの設定 | Chef、Puppet、Ansible など（OS やソフトの設定手順をコードにして、自動で実行する） |
| 環境の用意 | Elastic Beanstalk（コードを渡すと、サーバーの用意と設定をまとめて行う） |

ただし、どの道具を使っても、サーバーを借りているのは利用者で、サーバーを持つ責任も利用者にあった。OS の更新、Python のバージョン、故障への対応、台数の見積もりなど。上の表の EC2 の列が表しているのは、この責任。

Lambda は、その責任を利用者に代わって引き受けた。作業を自動にするのではなく、作業そのものを利用者から無くし、利用者はコードを Lambda に渡すだけで済む形にした。ここが新しい点。

EC2 は 2006 年、Lambda は 2014 年に公開された。その間の約 8 年は、AWS でプログラムを動かす基本の方法が、EC2 で仮想サーバーを借りることだった。Lambda が登場した後も、EC2 は使われ続けている。Lambda に合わない処理があるため。どんな処理が合わないか、その場合に何を使うかは、この後の「制約」と「Lambda に合わないときの選び先」に示す。

お店でいうと、EC2 は店舗を借りて、自分で雇った料理人（Lambda ではない）を常駐させる形。客が来なくても家賃と人件費がかかり、店舗の修繕や、混んだときの人手集めも自分で行う。これに対して Lambda は料理人そのもので、注文が入ったときだけ働き、レシピ（`src/app.py`）どおりに作る。厨房（実行環境）も Lambda が用意する。料金は、作った回数と時間の分だけかかる。

このような仕組みを「サーバーレス（serverless）」と呼ぶ。サーバーがなくなるわけではなく、AWS の側で動いている。利用者がサーバーを扱わない、という意味の呼び名。

Lambda は、利用者がサーバーを扱わない代わりに、動かせる処理に次の制約がある。制約に合わない処理は、Lambda ではなく別のサービスで動かす。右の列は、その場合の選び先で、Fargate などは表の後で説明する。

| 制約 | 内容 | 合わない場合の選び先 |
|---|---|---|
| 実行時間の上限 | 1 回の実行は最大 15 分。このサンプルでは `template.yaml` の `Timeout: 10` で 10 秒にしている | 15 分を超える処理（長時間のデータ処理など）は、EC2 か Fargate で動かす |
| 最初の呼び出しの遅れ | しばらく呼ばれていないと、次の呼び出しで実行環境の準備から始まり、その分だけ返事が遅くなる（コールドスタート。3 章の「起動したときと、注文が来たとき」） | 遅れが困る場合は、実行環境を前もって用意しておく Lambda の設定（Provisioned Concurrency。追加の料金がかかる）か、常に起動している EC2 や Fargate |
| 状態が残らない | 実行環境は片付けられることがあり、メモリに置いた値は次の呼び出しで残っていないことがある。残したいデータは S3 やデータベースに置く | メモリに値を持ち続ける処理や、接続をつなぎ続ける処理は、常に起動している EC2 や Fargate |
| 動かす環境を選べる範囲 | Python などのバージョンは Lambda が用意したものから選ぶ。小さな更新は Lambda が当てるが、`python3.14` のようなバージョン自体のサポートには期限がある。期限が近づいたら `Runtime` を新しいバージョンに書き換えてデプロイし直す | 決まった OS やソフトが要る場合は、EC2 か Fargate。必要なものをコンテナにまとめて、Lambda で動かす方法もある |

### Lambda に合わないときの選び先

上の表に出てきた Fargate とコンテナを含めて、選び先を並べる。

| 選び先 | 内容 | サーバーの世話 |
|---|---|---|
| EC2 | 仮想サーバーを借りて、プログラムを自分で動かす。OS や性能を細かく決められる。常に起動しておける | 自分で行う |
| Fargate | コンテナイメージを ECR に置いて指定すると、AWS 側のサーバーで動かしてくれる（利用者はサーバーを選ばず、借りない）。常に起動しておける。Amazon ECS（コンテナを管理するサービス）の動かし方の 1 つ | Fargate が行う |
| Lambda（コンテナ版） | プログラムをコンテナの形で渡す Lambda。動かす環境を選べる範囲は広がるが、実行時間の上限などの制約は変わらない | Lambda が行う |

コンテナは、プログラムと、その動作に必要なもの（Python、ライブラリ、設定など）を 1 つにまとめた箱。Docker が代表的で、どこで動かしても同じ環境になる。ECS がコンテナを動かす場所は、次の 4 つ。

| 動かす場所 | 内容 | サーバーの世話 |
|---|---|---|
| EC2 | 自分で借りた EC2 のサーバーで動かす | 自分で行う |
| Fargate | AWS 側のサーバーで動かす。サーバーは選ばない | AWS が行う |
| ECS Managed Instances | EC2 のサーバーで動かす。サーバーの用意と管理は AWS が行い、サーバーの種類は自分で選べる | AWS が行う |
| External（ECS Anywhere） | 自分の会社などが持つサーバー（オンプレミス）のように、AWS の外にあるサーバーで動かす | 自分で行う |

1 つのクラスター（ECS で管理するサーバーとコンテナのまとまり）に、複数の動かす場所を混ぜられる。このサンプルの文書では、対になる EC2 と Fargate を中心に説明する。

参考: [Amazon ECS launch types and capacity providers（AWS 公式）](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/capacity-launch-type-comparison.html)

コンテナの置き場は、コンテナイメージ（箱の中身を固めたファイル）を保管するレジストリで、AWS では Amazon ECR（Elastic Container Registry）。Docker Hub など AWS の外のレジストリも使える。Fargate で動かす流れは次のとおり。

1. 手元でコンテナイメージを作り、ECR に置く
2. ECS に、どのイメージを、どれだけのメモリと CPU で動かすかを登録する
3. Fargate が、AWS が持つサーバーの空きにイメージを取り出して動かす

サーバーは AWS の側にあり、利用者の画面には出ない。「サーバーを借りない」は、サーバーがなくなる意味ではなく、サーバーを選ぶ・世話する作業が利用者に無いという意味。コンテナ版の Lambda も、イメージを ECR に置く点は同じ。

使い分けの流れは次のとおり。

1. 処理が上の制約に当てはまらなければ、Lambda
2. 当てはまるときは、サーバーの世話をしたくなければ Fargate、サーバーの OS や性能を細かく決めたければ EC2

### 初めて使うときの EC2 と Fargate

どちらから始めるかは、すでに知っていること、学びたいことで変わる。

| | EC2 | Fargate |
|---|---|---|
| 最初に覚えること | ・サーバーへのログイン（SSH：離れたサーバーを、手元の端末から操作する方法）<br>・ネットワークの設定（VPC：AWS 上の自分専用のネットワーク、セキュリティグループ：通信の出入りを許可するルール）<br>・OS の更新 | ・コンテナ（Docker）<br>・ECR にイメージを置く手順<br>・ECS の設定（クラスター：コンテナを動かす場所のまとまり、タスク定義：どのイメージを、どれだけの CPU とメモリで動かすかの指定） |
| 手元の知識との近さ | 手元の Linux の使い方がそのまま使える | Docker を知らないと、最初の壁になる |
| サーバーの世話 | 自分で行う | AWS が行う |
| 向く場合 | 「サーバーとは何か」から学びたい。コンテナを使わず、プログラムを直接置いて動かしたい | Docker をすでに使っている、または使う予定。OS の更新や台数の管理を避けたい |

Docker を使う前提なら Fargate、使わずに最短で動かしたいなら EC2 から始める形になる。このリポジトリは Docker を使わないため、学ぶ順番は Lambda、EC2、Fargate の順がたどりやすい。

### 運転にたとえると

EC2、ECS Managed Instances、Fargate、Lambda の違いは、車の運転にたとえられる。お店のたとえ（1 章）とは別の、この節だけの例え。

| | 運転でいうと | 自分で行うこと | 引き換えに得るもの |
|---|---|---|---|
| EC2 | マニュアル車 | サーバーの選択、OS の更新、台数の増減 | OS や性能を細かく決められる |
| ECS Managed Instances | セミオートマ車 | サーバーの種類の選択 | サーバーの用意と管理は AWS が行い、種類は選べる |
| Fargate | オートマ車 | コンテナの中身を決める | 手間が少ない |
| Lambda | タクシー | 行き先（コード）を伝える | 運転の操作がなく、乗った分だけ料金がかかる |

この例えは、手間と細かさの関係だけを表している。料金の高い安いは使い方で変わり、マニュアルだから安い、オートマだから高いとは決まっていない。

## 2. 注文が来たときの流れ（手順書 8 章の `curl`）

```
Mac
   │  curl ".../hello?name=test"
   ▼
API Gateway（受付）── 「/hello への注文」として受け付け、料理人（Lambda）に回す
   │
   ▼
Lambda（料理人）──── app.py を実行して {"message": "Hello, test!"} を作る
   │         └──→ CloudWatch Logs（日誌）に記録する
   ▼
API Gateway（受付）
   │
   ▼
Mac に {"message": "Hello, test!"} が返る
```

## 3. ハンドラ：料理人（Lambda）が注文ごとに開くレシピのページ

`src/app.py` の `lambda_handler` は「ハンドラ」と呼ばれる関数。Lambda が呼び出す入口の関数で、注文（リクエスト）が来るたびに 1 回呼ばれる。Lambda が起動したときに 1 回だけ呼ばれるものではない。英語の handle は「処理する、さばく」という意味。

### Lambda がハンドラを見つける仕組み

どの関数を呼ぶかは、`template.yaml` の `Handler` で指定している。

```yaml
Handler: app.lambda_handler
#        ^^^ ^^^^^^^^^^^^^^
#        |   関数の名前（def lambda_handler）
#        ファイルの名前（app.py から .py を除いたもの）
```

関数の名前は自由に決められる。この指定と、`app.py` の関数の名前が合っていれば動く。

### 起動したときと、注文が来たとき

```python
import json          # ① 起動したときに 1 回だけ実行される

def lambda_handler(event, context):     # ② 注文が来るたびに実行される
    params = event.get("queryStringParameters") or {}
    name = params.get("name") or "World"
    return {...}
```

| タイミング | 実行される部分 | お店でいうと |
|---|---|---|
| 起動したとき（コールドスタート） | ファイルの一番外側（`import json` など） | 料理人（Lambda）が出勤して、包丁や鍋を準備する |
| 注文が来るたび | `lambda_handler` の中身 | 注文票を見て、料理を作る |

Lambda の実行環境は、一度起動すると、しばらく待機する。待機中に次の注文が来ると、起動の部分は実行せず、`lambda_handler` だけを実行する。しばらく注文がないと片付けられ、次の注文で起動からやり直す。

待機する時間は決まっておらず、AWS も保証していない。1 章の制約の表にある「1 回の実行は最大 15 分」は、1 回の実行にかかれる時間の上限で、待機する時間とは別のもの。

### ログの読み方

手順書 8 章で `curl` を `?name=test` 付きで 2 回、付けずに 2 回呼んだときの、CloudWatch Logs のログの例（`RequestId` などは省略。`event:{ ... }` と `context:{ ... }` の中身も省略し、2 回目以降の `REPORT` は一部だけ示している）。

```text
INIT_START Runtime Version: python:3.14...
START RequestId: ...
event:{ ... }  @lambda_handler in app.py
context:{ ... }  @lambda_handler in app.py
name:{ test }  @lambda_handler in app.py
END RequestId: ...
REPORT RequestId: ... Duration: 1.95 ms Billed Duration: 82 ms Memory Size: 128 MB Max Memory Used: 38 MB Init Duration: 79.74 ms
START RequestId: ...
event:{ ... }  @lambda_handler in app.py
context:{ ... }  @lambda_handler in app.py
name:{ test }  @lambda_handler in app.py
END RequestId: ...
REPORT RequestId: ... Duration: 1.53 ms Billed Duration: 2 ms Memory Size: 128 MB Max Memory Used: 38 MB
START RequestId: ...
event:{ ... }  @lambda_handler in app.py
context:{ ... }  @lambda_handler in app.py
name:{ World }  @lambda_handler in app.py
END RequestId: ...
REPORT RequestId: ...
START RequestId: ...
event:{ ... }  @lambda_handler in app.py
context:{ ... }  @lambda_handler in app.py
name:{ World }  @lambda_handler in app.py
END RequestId: ...
REPORT RequestId: ...
```

1 回の呼び出しで、次の 6 行が出る。

| 行 | 意味 |
|---|---|
| `START` | `lambda_handler` の実行が始まった |
| `event:{ ... }` | `print` の出力。リクエストの情報が入った辞書 |
| `context:{ ... }` | `print` の出力。Lambda 側の情報 |
| `name:{ ... }` | `print` の出力。`?name=` を付けない場合は `World` になる |
| `END` | `lambda_handler` の実行が終わった |
| `REPORT` | 実行時間（`Duration`）、料金の計算に使う時間（`Billed Duration`）、使ったメモリ（`Max Memory Used`） |

一番上の `INIT_START` は、Lambda が起動したとき（コールドスタート）に 1 回だけ出る行。最初の `REPORT` にだけ、起動にかかった時間 `Init Duration` が付く。2 回目以降は起動済みの実行環境が使い回されるため、`INIT_START` の行は出ない。しばらく呼ばれずに実行環境が片付けられると、次の呼び出しで新しいログストリームが作られ、`INIT_START` から始まる。

### 引数と戻り値

| | 中身 | お店でいうと |
|---|---|---|
| `event` | リクエストの情報（URL の `?name=test` など）が入った辞書 | 注文票 |
| `context` | 残りの実行時間など、Lambda 側の情報。このサンプルでは、ログに出すだけで処理には使っていない | 厨房の状況メモ |
| 戻り値の辞書 | ステータスコード、ヘッダー、本文。API Gateway がこれを HTTP の返事に変える | 出来上がった料理 |

`tests/test_app.py` は、この `event` を自分で作って `lambda_handler` に直接渡している。このため、AWS を使わずに Mac の中でテストできる。

### 戻り値の辞書の形

`lambda_handler` は、次の 3 つのキーを持つ辞書を返す。

| キー | 値の型 | 中身 |
|---|---|---|
| `statusCode` | 整数 | HTTP のステータスコード（200 は成功） |
| `headers` | 辞書 | HTTP のヘッダー |
| `body` | 文字列 | HTTP の本文。`json.dumps` で辞書を JSON の文字列に変えたもの（辞書のままではない） |

キーの名前は、Python や Lambda が決めたものではなく、API Gateway が Lambda の戻り値を読むときの決まり（HTTP API の「ペイロード形式バージョン 2.0」）。

| 決めているもの | 決めている内容 |
|---|---|
| Python | 辞書を返せること。キーの名前は自由 |
| Lambda | `lambda_handler` の戻り値を、呼び出し元にそのまま渡すこと |
| API Gateway | 渡された辞書の `statusCode`、`headers`、`body` を読んで、HTTP の返事を作ること |

curl に表示されるのは、`body` の文字列だけ。`tests/test_app.py` のように API Gateway を通さずに呼ぶ場合、戻り値はただの辞書。

### 返事の文字列ができるまで（`?name=test` → `Hello, test!`）

`curl "$URL?name=test"` の返事 `{"message": "Hello, test!"}` は、`src/app.py` の次の行で作られる。

```python
"body": json.dumps({"message": f"Hello, {name}!"}, ensure_ascii=False),
```

`Hello, ` と `!` はこの行に直接書かれている。`test` はコードの中にはなく、URL の `?name=test` から来る。

| 順番 | 場所 | 起きること |
|---|---|---|
| 1 | curl | `GET /hello?name=test` を送る |
| 2 | API Gateway | URL の `?` より後ろを `event["queryStringParameters"]` に入れ、`lambda_handler` を呼ぶ。中身は `{"name": "test"}` |
| 3 | `params = event.get("queryStringParameters") or {}` | `params` が `{"name": "test"}` になる |
| 4 | `name = params.get("name") or "World"` | `name` が `"test"` になる |
| 5 | `f"Hello, {name}!"` | `{name}` に `name` の値が入り、`"Hello, test!"` になる |

`curl "$URL"` のように `?name=...` を付けない場合は、4 で `name` が `"World"` になり、`Hello, World!` が返る。

## 4. お店を建てる仕組み（手順書 7 章の `sam deploy`）

受付、料理人（Lambda）、日誌、社員証を 1 つずつ手で作る代わりに、設計図を渡してまとめて建ててもらう。

デプロイとは、プログラムと、それが動くための仕組み一式を AWS 上に用意し、インターネットから呼び出せる状態にすること。お店でいうと、設計図とレシピを渡してお店を建ててもらい、開店することに当たる。`sam deploy` では、次の 2 つが起きる。

1. ビルドしたもの（`app.py` を zip にしたもの）を、SAM 用の S3 バケットに置く（箱を資材置き場に運ぶ）
2. CloudFormation が `template.yaml` どおりに、Lambda、API Gateway、ロググループ、IAM ロールを作る、または更新する（建設会社が設計図どおりにお店を建てる）

開店したお店の窓口（API の URL）はインターネットに公開される。手順書 8 章では Mac の `curl` から呼び出しているが、URL を知っていれば、どの端末からでも呼び出せる。

| 登場するもの | お店でいうと | 役割 |
|---|---|---|
| `template.yaml` | 設計図 | 「受付（API Gateway）1 つ、料理人（Lambda）1 人、日誌（CloudWatch Logs）1 冊」のように、作るものが書いてある |
| CloudFormation | 建設会社 | 設計図どおりに、全部まとめて建てる。撤去も全部まとめて行う |
| スタック | 建ったお店一式 | CloudFormation が 1 つの設計図から作った、リソース（受付、料理人、日誌、社員証）のまとまり。まとめて作り、まとめて更新し、まとめて消す単位になる。このサンプルでは、`aws-lambda-minimal` という名前のスタックが 1 つできる |
| SAM（Serverless Application Model） | 建設会社への発注を代行する業者 | CloudFormation のテンプレートを Lambda 向けに短く書け、ビルドからデプロイまでをコマンドでまとめて行える道具で、リソースを実際に作るのは CloudFormation。名前は「サーバーレスのアプリを書くための決まった書き方」という意味。次の 2 つを指す。<br>・テンプレートの書式：設計図を短く書ける（`template.yaml` の `Transform: AWS::Serverless-2016-10-31` がその印）<br>・`sam` コマンド（SAM CLI。CLI は Command Line Interface の略）：建設会社への依頼を代行する |
| SAM 用の S3 バケット | 資材置き場 | レシピ（コード）を建設会社に渡すために置いておく場所。`aws-sam-cli-managed-default` スタックとして作られる |

### CloudFormation とは

CloudFormation は、AWS のリソースを、コンソールで 1 つずつ作る代わりに、「作りたいものの一覧」を書いたファイルから、まとめて作ってくれるサービス。Lambda や API Gateway と同じく、AWS が提供しているサービスの 1 つ。

#### 何が作れるか

Lambda 専用ではない。AWS の多くのサービスのリソースを、同じ書き方で作れる。

| 作るもの | 例 |
|---|---|
| 関数と API | Lambda の関数、API Gateway の HTTP API |
| サーバー | EC2 のサーバー |
| 保存先 | S3 のバケット、データベース |
| 権限とネットワーク | IAM ロール、VPC（AWS 上の自分専用のネットワーク） |
| ログ | CloudWatch Logs のロググループ |

このサンプルは Lambda と API Gateway を作るので、CloudFormation が Lambda の道具に見える。実際に Lambda 向けなのは、CloudFormation の上に乗っている SAM の方（SAM の節）。

#### テンプレートの例

テンプレートは、作りたいリソースを並べたファイル。S3 のバケットを 1 つ作るだけなら、次の 3 行で済む。

```yaml
Resources:
  MyBucket:
    Type: AWS::S3::Bucket
```

`MyBucket` は自分で付ける呼び名、`Type` は作るリソースの種類（`AWS::S3::Bucket` は S3 のバケット）。このファイルを CloudFormation に渡すと、バケットが 1 つできる。リソースを増やすときは、同じ形で行を足す。このサンプルの `template.yaml` は、Lambda、ロググループなどを同じ形で並べたもの。

#### 動き方

1. テンプレートを CloudFormation に渡す
2. CloudFormation が、書いてあるリソースを、作る順番を考えながら作る（IAM ロールを先に作ってから Lambda を作る、など）
3. 作ったものが、スタックとして 1 つにまとまる

同じテンプレートを渡せば、何度でも同じものができる。スタックを削除すれば、中のリソースもまとめて消える。

| | 内容 | このサンプルでは |
|---|---|---|
| 渡すもの | 作ってほしいリソースを書いたファイル（テンプレート） | `template.yaml` |
| 行うこと | テンプレートを読み、書いてあるリソースを順番に作る | Lambda、API Gateway など 6 つのリソースを作る |
| できるもの | 作ったリソースのまとまり（スタック） | `aws-lambda-minimal` |
| 見る場所 | コンソールの「CloudFormation」の画面 | スタックの一覧に `aws-lambda-minimal` が表示される |

### スタックとリソース

- **リソース**：AWS の上で実際に動いたり、データを持ったりする個々のもの。Lambda の関数、HTTP API、ロググループ、S3 バケットなど。
- **スタック**：CloudFormation が 1 つのテンプレートからリソースを作り、集合としてまとめたもの。スタック自体は動かず、データも持たない。中のリソースを、まとめて作る・変える・消すための管理の単位。

`sam deploy` のとき、CloudFormation は次の順に動く。

1. テンプレートを受け取り、スタックを作る。この時点では、スタックは空の名簿。
2. テンプレートに書いてあるリソースを、1 つずつ作る。
3. 作ったリソースを、そのつどスタックの名簿に書き込む。

「まとめる」は、同じ名簿に載せることを指す。リソースどうしをつないだり、1 か所に集めたりするわけではない。Lambda と API Gateway がつながっているのは、テンプレートにそう書いたからで、スタックとは関係がない。名簿があるので、CloudFormation は更新のときに名簿とテンプレートを比べて変更点（`+ Add`、`* Modify` など）を判断し、削除のときに名簿のリソースをまとめて消せる。

スタックは、管理表（名簿、台帳）にたとえられる。ただし、普通の管理表との違いが 1 つある。

| | 普通の管理表 | スタック |
|---|---|---|
| 載っているもの | 管理するものの一覧 | 属するリソースの一覧 |
| 表を書き換えると | 現物は変わらない | 更新で、リソースが作られる・変わる・消える |
| 表を消すと | 現物は残る | 削除で、中のリソースもまとめて消える |
| 元になるもの | | テンプレート（このサンプルでは `template.yaml`）。設計図が元になり、建てた建物の台帳がスタックに当たる |

スタックの名簿に載らないリソースもある（コンソールで手で作ったもの、AWS が最初から作った IAM ロールなど。7 章の「スタックが括弧付きの理由」）。

| | リソース | スタック |
|---|---|---|
| 実体 | ある（呼び出せる、データを持つ） | ない（リソースの一覧と管理情報だけ） |
| 例 | `HelloFunction`（Lambda の関数） | `aws-lambda-minimal` |
| 作る方法 | スタック経由でも、コンソールで手で作っても作れる | CloudFormation（`sam deploy`）だけ |
| 関係 | 1 つのスタックに属するか、どのスタックにも属さない | 複数のリソースを持つ |

このサンプルでは、テンプレート 1 つ（`template.yaml`）から、スタック 1 つ（`aws-lambda-minimal`）と、リソース 6 つが作られる。`template.yaml` に書いているのは `HelloFunction` と `HelloFunctionLogGroup` の 2 つで、残りの 4 つは SAM が追加する（手順書 7 章の変更点の一覧の表）。

CloudFormation が受け取るのは、`template.yaml` そのものではない。`sam build` が作った `.aws-sam/build/template.yaml`（コードの場所などを書き換えたもの）を、`sam deploy` が S3 にアップロードして渡す。CloudFormation は `Transform` に従って SAM の書き方を広げてから、リソースを作る。中身のもとは `template.yaml`。

#### このアカウントのスタック

CloudFormation のコンソールの「スタック」には、次の 2 つが表示される。

| | `aws-lambda-minimal` | `aws-sam-cli-managed-default` |
|---|---|---|
| 何か | このサンプルの本体 | SAM 用のファイル置き場 |
| テンプレート | `template.yaml` | SAM CLI の中に用意されているもの |
| 中のリソース | Lambda の関数、HTTP API、ロググループ、IAM ロールなど 6 つ | S3 バケット（`SamCliSourceBucket`）と、そのアクセス設定（`SamCliSourceBucketBucketPolicy`）の 2 つ |
| 作られたとき | 初回の `sam deploy`（`sam delete` の後は、次の `sam deploy`） | そのリージョンで初めて `sam deploy` を実行したとき |
| 説明の列 | `template.yaml` の `Description` | `Managed Stack for AWS SAM CLI` |
| `sam delete` で | 消える | 消えない（同じリージョンの別の SAM アプリと共用するため） |

`sam deploy` では、SAM がビルドしたコード（zip）とテンプレートを `aws-sam-cli-managed-default` の S3 バケットに置き、CloudFormation がそれを使って `aws-lambda-minimal` のリソースを作る。

ステータスの列の `CREATE_COMPLETE` は「作成に成功し、その後は変更していない」、`UPDATE_COMPLETE` は「作った後に更新され、更新に成功した」という意味。

#### スタック名を決めている場所

スタック名は、テンプレートの中身ではなく、デプロイするときに CloudFormation に渡す値。`template.yaml` には書かれていない。SAM では、次のどれかで渡す。上にあるものほど優先される。

| 渡し方 | 例 |
|---|---|
| コマンドのオプション | `sam deploy --stack-name test-stack` |
| `samconfig.toml` の `stack_name` | `stack_name = "aws-lambda-minimal"` |
| `sam deploy --guided` の質問への答え | `Stack Name [sam-app]: aws-lambda-minimal` |

このサンプルでは、`samconfig.toml` に `stack_name` が書かれているので、`samconfig.toml` で指定している形になっている。同じ `template.yaml` から、`--stack-name` で別の名前を渡すと、別のスタックが作られる。`aws-sam-cli-managed-default` は、SAM CLI が決めている固定の名前。`samconfig.toml` の `resolve_s3 = true` が、このスタックの S3 バケットを使う（なければ作る）設定。

### SAM を使うと、必ず CloudFormation が使われる

SAM は、CloudFormation のテンプレートを Lambda 向けに短く書け、ビルドからデプロイまでをコマンドでまとめて行える道具で、リソースを実際に作るのは CloudFormation。`sam deploy` を実行すると、必ず CloudFormation が使われる。CloudFormation を使うかどうかを選ぶ設定はなく、どのファイルにも「CloudFormation を使う」という設定は書いていない。

`sam deploy` は `template.yaml` を CloudFormation に渡して、リソースの作成を依頼する。CloudFormation を直接操作することはない。`sam deploy` の実行中に表示される `CREATE_IN_PROGRESS`、`CREATE_COMPLETE` などは、CloudFormation がリソースを作っている途中経過。

設定ではないが、ファイルの中には CloudFormation 用であることを示す記述がある。

| 場所 | 記述 | 意味 |
|---|---|---|
| `template.yaml` | `AWSTemplateFormatVersion: "2010-09-09"` | CloudFormation のテンプレートであることを示す |
| `template.yaml` | `Transform: AWS::Serverless-2016-10-31` | SAM の短い書き方で書いていることを示す。CloudFormation がこれを本来の書き方に展開する |
| `samconfig.toml` | `capabilities = "CAPABILITY_IAM"` | CloudFormation に、IAM ロールを作ることを許可する設定 |

`template.yaml` は、SAM の書き方を使って書いた CloudFormation のテンプレート。

### SAM とは

SAM（Serverless Application Model）は、CloudFormation のテンプレートを Lambda 向けに短く書け、ビルドからデプロイまでをコマンドでまとめて行える道具で、リソースを実際に作るのは CloudFormation。Amazon のクラウド事業の部門である AWS が開発していて、オープンソースとしてソースコードが GitHub に公開されている（`aws/serverless-application-model`、`aws/aws-sam-cli`）。

| 部分 | 中身 | このサンプルでの例 |
|---|---|---|
| テンプレートの書き方（SAM の書式） | Lambda や API を短く書ける書き方。CloudFormation が `Transform` で本来の書き方に広げる | `template.yaml` の `AWS::Serverless::Function` と `Events: HttpApi` |
| コマンド（SAM CLI） | ビルド、アップロード、デプロイ、削除、ログ表示をまとめて行うコマンド | `sam build`、`sam deploy`、`sam delete`、`sam logs` |

SAM を使わずに CloudFormation だけを使う場合と比べると、次の違いがある。

| 作業 | SAM を使う場合 | CloudFormation だけの場合 |
|---|---|---|
| テンプレート | 2 つのリソースを書く | 6 つのリソースをすべて自分で書く（IAM ロールの権限、API の設定、呼び出し許可など） |
| コードの準備 | `sam build` がまとめる | 自分で zip にする |
| アップロード | `sam deploy` が S3 に置く | S3 バケットを自分で作り、zip を自分で置く |
| デプロイ | `sam deploy` | `aws cloudformation deploy --stack-name ...` |
| 設定の保存 | `samconfig.toml` | 毎回コマンドに書く |

お店でいうと、CloudFormation が建設会社で、SAM は建設会社への発注を代行する業者。設計図を短く書けるようにし、材料（コード）の運び込みも引き受ける。最後に建てるのは、どちらの場合も CloudFormation。

#### 対応する範囲

SAM は AWS だけに対応している。リソースを実際に作るのは CloudFormation で、CloudFormation は AWS のリソースだけを作る AWS のサービスのため。SAM で Azure や Google Cloud のリソースは作れない。

AWS の中でも、SAM の短い書き方が使えるのは、Lambda、API Gateway などのサーバーレスのリソースだけ。ほかの AWS のリソース（データベースやネットワークなど）も、CloudFormation の書き方で同じテンプレートに書けば作れる。

| 道具 | 対応する範囲 |
|---|---|
| SAM | AWS のみ（サーバーレス向けの短い書き方がある） |
| CloudFormation | AWS のみ |
| Terraform | AWS、Azure、Google Cloud、GitHub など（[terraform.md](terraform.md)） |

CloudFormation 以外の道具で AWS のリソースを作る方法もある（Terraform など）。その場合は SAM を使わず、その道具を使う。README の「次のステップ」にある Terraform 版が、それに当たる。Terraform と SAM の違いは [terraform.md](terraform.md) にある。

### 手でリソースを作る場合との違い

CloudFormation（SAM）を使わずにリソースを作る方法として、コンソールで 6 つのリソース（Lambda、IAM ロール、ロググループ、HTTP API、ステージ、呼び出し許可）を 1 つずつ手で作る方法がある。その場合と比べると、次の違いがある。

| | 手で作る場合 | CloudFormation を使う場合 |
|---|---|---|
| 作る | 画面を何度も操作する。作る順番（IAM ロール → Lambda → ロググループなど）も自分で考える | `template.yaml` に書いた内容で、順番も含めてまとめて作られる（`sam deploy` の出力に、作られた順番が表示される） |
| 消す | 1 つずつ探して消す。消し忘れると、料金がかかり続ける場合がある | スタックを削除すると、中身もまとめて消える（`sam delete`） |
| もう一度作る | 手順を覚えていないと、同じものを再現できない | 同じテンプレートから、何度でも同じものが作られる（手順書 10 章で消した後に、同じものを作り直せる） |
| 変更する | どこを変えたかを自分で管理する | 変更前に、増える・変わる・消えるリソースの一覧（変更セット）が表示される |

インフラ（サーバーや API などの仕組み）を、このようにファイル（コード）で管理する方法を IaC（Infrastructure as Code）と呼ぶ。CloudFormation と SAM は、AWS の IaC の道具。`sam deploy` は、SAM の書式で短く書いたテンプレートを CloudFormation の書式に展開して、CloudFormation に渡す。リソースを実際に作るのは CloudFormation。

### 設計図の中の呼び名（HelloFunction など）

`sam deploy` の出力やコンソールに出る `HelloFunction`、`HelloFunctionRole` などは、AWS が決めた用語ではなく、設計図（`template.yaml`）の中でのリソースの呼び名。CloudFormation では LogicalResourceId と呼ぶ。

#### 自分で付けた呼び名

`template.yaml` に書いている名前。英単語をつなげて付けていて、別の名前に変えても動く。

```yaml
Resources:
  HelloFunction:            # 「Hello を返す関数（Function）」の意味で付けた名前
    Type: AWS::Serverless::Function
    ...
      Events:
        HelloApi:           # 「Hello の API」の意味で付けたイベントの名前
          Type: HttpApi

  HelloFunctionLogGroup:    # 「HelloFunction のロググループ」の意味で付けた名前
    Type: AWS::Logs::LogGroup
```

#### SAM が自動で付ける呼び名

SAM が自動で追加するリソースには、`ServerlessHttpApi` を除いて、上の名前に役割を表す単語をつなげた名前が付く。後ろの単語を見ると、何のためのリソースかが分かる。

| 呼び名 | 分解すると | 意味 |
|---|---|---|
| `HelloFunctionRole` | `HelloFunction` + `Role` | HelloFunction の IAM ロール（社員証） |
| `HelloFunctionHelloApiPermission` | `HelloFunction` + `HelloApi` + `Permission` | HelloApi が HelloFunction を呼び出してよいという許可 |
| `ServerlessHttpApi` | SAM が使う決まった名前 | SAM が作る HTTP API（受付の窓口） |
| `ServerlessHttpApiApiGatewayDefaultStage` | `ServerlessHttpApi` + `ApiGateway` + `DefaultStage` | その HTTP API の標準のステージ（営業設定） |

#### AWS 上の実際の名前

呼び名は設計図の中だけで使う名前。AWS 上のリソースには、スタック名と呼び名を元に、別の名前が付く。

```
設計図の中の呼び名   HelloFunction
AWS 上の名前         aws-lambda-minimal-HelloFunction-XXXXXXXXXXXX
                     ^^^^^^^^^^^^^^^^^^ ^^^^^^^^^^^^^ ^^^^^^^^^^^^
                     スタック名          呼び名         ランダムな文字列
```

コンソールの Lambda の画面には、AWS 上の名前で表示される。ランダムな文字列の部分は、`sam delete` の後にデプロイしてスタックを作り直すと変わる。スタックがある状態での再デプロイ（更新）では変わらない。

### 設計図の中の `${...}`（`!Sub`）

`template.yaml` では、`!Sub` を付けた文字列の中の `${...}` が、デプロイのときに実際の値に置き換わる。

`!Sub`、`!Ref`（CloudFormation の組み込み関数）や `${AWS::Region}`（擬似パラメータ）は、YAML の機能ではなく、CloudFormation の機能。`template.yaml` は CloudFormation のテンプレートなので、デプロイのときに CloudFormation が読んで置き換える。CloudFormation が読まない YAML ファイル（GitHub Actions の設定ファイルなど）に同じように書いても、置き換わらない。

```yaml
Value: !Sub https://${ServerlessHttpApi}.execute-api.${AWS::Region}.amazonaws.com/hello
```

`${...}` に入る名前は、次の 3 種類。

| 書き方 | 何を指すか | 定義している場所 | このサンプルでの値の例 |
|---|---|---|---|
| `${HelloFunction}` | `template.yaml` の `Resources:` に書いた呼び名 | `template.yaml` | Lambda の実際の名前（`aws-lambda-minimal-HelloFunction-...`） |
| `${ServerlessHttpApi}` | SAM が自動で作るリソースの呼び名 | SAM（`Events` の `HttpApi` から作られる） | API の ID（`xxxxxxxxxx` のような 10 文字の英数字） |
| `${AWS::Region}` | 擬似パラメータ | CloudFormation が最初から用意している（どこにも書かない） | デプロイ先のリージョン（`ap-southeast-2`） |

擬似パラメータ（Pseudo Parameter）は、CloudFormation がスタックを作るときに自動で値を入れる変数。宣言しなくても、どのテンプレートでも使える。名前は `AWS::` で始まる。主なものは次のとおり。

| 擬似パラメータ | 入る値 |
|---|---|
| `AWS::Region` | スタックを作るリージョン。このサンプルでは `samconfig.toml` の `region` で指定したもの |
| `AWS::AccountId` | AWS アカウントの ID |
| `AWS::StackName` | スタック名 |

URL にリージョンを直接書かずに `${AWS::Region}` を使っているのは、別のリージョンにデプロイしたときにも正しい URL になるようにするため。

参考: [Pseudo parameters reference（AWS 公式）](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/pseudo-parameter-reference.html)

## 5. コマンドが何をしているか

手順書で使う順に並べている。`sam deploy --guided` と `sam deploy` は、手順書 7 章の A と B に当たり、どちらか 1 つを使う（違いは表の後にある）。

| コマンド | 章 | お店でいうと |
|---|---|---|
| `pytest` | 6 | 開店前に、レシピどおり作れるかを台所で試作する（AWS は使わない） |
| `sam build` | 7 | レシピと設計図を、建設会社に渡せる形に箱詰めする（Mac の中だけで行う） |
| `sam deploy --guided` | 7（A） | 箱を資材置き場に運び、建設会社に「この設計図で建てて」と依頼する。`--guided`（案内付き）を付けたので、店名や場所などを窓口で 1 つずつ聞かれる。答えは `samconfig.toml` に控えとして残る。控えのリージョンが自分のプロジェクトと違うときや、設定を変えたいときは、こちらを使う |
| `sam deploy` | 7（B）、9 | 控え（`samconfig.toml`）の店名や場所を使って、建設会社に依頼する。控えがあるので、もう一度聞かれることはない。お店があれば改装になり、スタックの状態は `UPDATE_COMPLETE` になる。お店がなければ（`sam delete` の後など）新しく建てて、`CREATE_COMPLETE` になる。控えの内容でよいときは、こちらを使う |
| `curl` | 8 | 客として窓口に注文してみる |
| `sam delete` | 10 | 建設会社に、お店を丸ごと撤去するよう依頼する。資材置き場は残る（手順書 10 章の手順で、手で片付けることもできる） |

### `--guided` を付ける場合と付けない場合

`--guided` は「案内付き」という意味のオプション。お店でいうと、建設会社に初めて依頼するときの「申込書の記入」に当たる。

| | `sam deploy --guided` | `sam deploy` |
|---|---|---|
| お店でいうと | 窓口で担当者に聞かれながら、申込書（店名、場所、社員証を作ってよいか など）を書く | 申込書の控えを見せて、「この内容で」と依頼する |
| 質問 | 出る | 出ない |
| 使う設定 | その場で答えた内容。答えは控え（`samconfig.toml`）に保存される | 控え（`samconfig.toml`）の内容 |
| 使う場面 | 控えのリージョンが自分のプロジェクトと違うとき、設定を変えたいとき、控えがないとき | 控えの内容でよいとき（初めてのデプロイ、2 回目以降、スタックを `sam delete` で消した後も含む） |

控えがない状態で `--guided` を付けずに `sam deploy` を実行すると、店名などが決まっていないため、デプロイできずにエラーになる。

### `sam deploy` 以外のデプロイ方法

AWS にリソースを作る方法は、`sam deploy` のほかにもある。この手順書で `sam deploy` を使うのは、次の 2 点のため。

- `template.yaml` に構成が残るので、同じものを何度でも作れ、`sam delete` でまとめて消せる。
- コマンドが少なく、最初に試す方法として手順が短い。

| 方法 | 内容 | `sam deploy` との関係 |
|---|---|---|
| `sam deploy` | SAM CLI が `template.yaml` を CloudFormation に渡し、CloudFormation がリソースを作る | この手順書で使う方法 |
| `aws cloudformation deploy` | AWS CLI から CloudFormation にテンプレートを渡す。コードを zip にして S3 に置く作業は、自分で行う | `sam deploy` が内部で行っている作業を、自分で行う形。作られるものは同じ |
| AWS マネジメントコンソール | ブラウザの画面で、Lambda や API Gateway を 1 つずつ作る | 設計図（`template.yaml`）が残らず、同じ構成を作り直しにくい。違いは 4 章の「手でリソースを作る場合との違い」にある |
| `aws lambda update-function-code` | 作成済みの Lambda 関数のコードだけを差し替える | 関数がすでにある場合の更新用。API Gateway などは作れない |
| AWS CDK（Cloud Development Kit） | 作りたいリソースを、YAML ではなく Python や TypeScript などのプログラミング言語で書く道具。書いたコードから CloudFormation のテンプレートを作り、CloudFormation がリソースを作る | `template.yaml` の代わりに、プログラミング言語で書く方式。SAM と同じく、CloudFormation の上に乗る道具 |
| Terraform | HashiCorp の別の道具で構成を書く。CloudFormation は使わない | [terraform.md](terraform.md) に、SAM との違いがある |
| GitHub Actions などの自動デプロイ | main ブランチへの push をきっかけに、`sam deploy` などを自動で実行する | 実行する場所が Mac から GitHub に移るだけで、中身は `sam deploy` と同じ。README の「次のステップ」にある |

`sam deploy`、`aws cloudformation deploy`、AWS CDK は、どれも CloudFormation がリソースを作る。Terraform だけが、CloudFormation を使わない別の仕組み。

### `samconfig.toml` の中身

`sam deploy --guided` の最後の質問 `Save arguments to configuration file` に `Y` と答えると、回答がこのフォルダの `samconfig.toml` に保存される（すでにあるファイルは上書きされる）。中身は次のようになる（`#` 以降は説明として付けたもので、実際のファイルにはない）。

```toml
[default.deploy.parameters]
stack_name = "aws-lambda-minimal"     # スタック名
region = "ap-southeast-2"             # リージョン
confirm_changeset = true              # デプロイ前に変更点の一覧を表示して確認する
capabilities = "CAPABILITY_IAM"       # IAM ロールを作ってよい
resolve_s3 = true                     # SAM 用の S3 バケットを自動で使う
s3_prefix = "aws-lambda-minimal"      # バケットの中でファイルを置くフォルダの名前
```

`sam deploy` は、`samconfig.toml` があると中身を読み込んで使う。このため、`--guided` を付けずに `sam deploy` だけで、同じ設定でデプロイできる。リポジトリに入っている `samconfig.toml` も、`--guided` で保存したものも同じ。スタックを `sam delete` で削除した後にもう一度デプロイする場合も同じ。

`--guided` を付けて実行した場合は、保存済みの回答が `[ ]` の中に表示される。Enter を押していくと、同じ設定のままになる。

### 変更セットの読み方

`sam deploy` は、リソースを作る前に「作る・変える・消すリソースの一覧」を表示する。この一覧を変更セット（changeset）と呼ぶ。スタックがない状態でデプロイしたときの例。

```
CloudFormation stack changeset
---------------------------------------------------------------------------------------------------
Operation       LogicalResourceId                          ResourceType               Replacement
---------------------------------------------------------------------------------------------------
+ Add           HelloFunctionHelloApiPermission            AWS::Lambda::Permission    N/A
+ Add           HelloFunctionLogGroup                      AWS::Logs::LogGroup        N/A
+ Add           HelloFunctionRole                          AWS::IAM::Role             N/A
+ Add           HelloFunction                              AWS::Lambda::Function      N/A
+ Add           ServerlessHttpApiApiGatewayDefaultStage    AWS::ApiGatewayV2::Stage   N/A
+ Add           ServerlessHttpApi                          AWS::ApiGatewayV2::Api     N/A
---------------------------------------------------------------------------------------------------
Deploy this changeset? [y/N]:
```

列の意味は次のとおり。

| 列 | 意味 |
|---|---|
| Operation | そのリソースに対して行う操作。`+ Add` は新しく作る、`* Modify` は変更する、`- Remove` は削除する |
| LogicalResourceId | `template.yaml` の中での呼び名（4 章の「設計図の中の呼び名」） |
| ResourceType | リソースの種類 |
| Replacement | `* Modify` のとき、作り直しになるか（`True`）、そのまま変更できるか（`False`）。`+ Add` では `N/A` |

各行のリソースは次のとおり。`template.yaml` に書いているのは `HelloFunction` と `HelloFunctionLogGroup` の 2 つで、残りの 4 つは SAM が自動で追加する。

| LogicalResourceId | 種類 | 役割 | `template.yaml` に書いているか |
|---|---|---|---|
| `HelloFunction` | Lambda の関数 | `src/app.py` を実行する | 書いている |
| `HelloFunctionLogGroup` | CloudWatch Logs のロググループ | Lambda のログを 7 日間保存する | 書いている |
| `HelloFunctionRole` | IAM ロール | Lambda がログを書き込むための権限 | SAM が追加 |
| `ServerlessHttpApi` | API Gateway の HTTP API | インターネットからのリクエストを受け付ける | SAM が追加（`Events` の `HttpApi` から） |
| `ServerlessHttpApiApiGatewayDefaultStage` | API Gateway のステージ | API を公開して呼び出せる状態にするための設定 | SAM が追加 |
| `HelloFunctionHelloApiPermission` | Lambda の呼び出し許可 | API Gateway が Lambda を呼び出してよいという許可 | SAM が追加 |

### `curl` コマンドの意味

手順書 8 章の動作確認で使うコマンドの意味。

- **`curl`**: URL に HTTP のリクエストを送り、返ってきた返事をターミナルに表示するコマンド。ブラウザで URL を開くのと同じことを、文字だけで行う。
- **`$URL`**: 直前の `URL=$(...)` で値を入れた変数。シェルが `$URL` を中身に置き換えてから curl を実行する。そのため、`curl "$URL?name=test"` は `curl "https://<ID>.execute-api.ap-southeast-2.amazonaws.com/hello?name=test"` と同じになる。
- **`?name=test`**: クエリ文字列。URL の `?` より後ろに `名前=値` の形で書き、サーバーに値を渡す。ここでは `lambda_handler` に `name` を渡している。
- **`"`（ダブルクォート）**: zsh では `?` がファイル名の検索に使われる特別な文字で、囲まないと `no matches found` というエラーになることがある。`"` で囲むと、URL がそのまま curl に渡る。

`name` を付けた場合と付けない場合（`World` になる）の 2 つを実行するのは、両方の動きを確かめるため。

### ビルドとデプロイが必要な場合

`src/app.py` を変えても、AWS 上の Lambda 関数のコードは変わらない。AWS に反映するには、`sam build` と `sam deploy` の両方が必要。

| コマンド | 必要な理由 |
|---|---|
| `sam build` | `sam deploy` がアップロードするのは `src/app.py` ではなく、`sam build` が `.aws-sam/build/` に作ったコピー。`sam build` を実行しないと、コピーは古いコードのまま |
| `sam deploy` | 新しいコピーを AWS にアップロードし、Lambda 関数のコードを置き換える。URL は変わらない |

次の場合は、ビルドとデプロイがなくても困らない。

| 場合 | 理由 |
|---|---|
| `pytest` で Mac の中でテストする | テストは `src/app.py` を直接呼び出す |
| コメントだけを変えた | AWS 上の動きは変わらない。AWS 上のコピーのコメントが古いまま残るだけ |

## 6. 準備の章（手順書 1〜5 章）

| 手順書の章 | お店でいうと |
|---|---|
| 2 章：AWS アカウント（プロジェクト）の作成 | お店を建てる土地を借りる契約 |
| 3 章：MFA の設定 | 土地の鍵を二重にする |
| 4 章：費用の確認 | 契約の残高（クレジット）と期限を確かめる |
| 5 章：`aws login` | Mac から建設会社に依頼できるように、本人確認を済ませる |

## 7. プロジェクト、AWS アカウント、リージョン、スタック、リソースの関係

新しい登録方式では、入れ物が次の順に入れ子になっている。

```text
AWS Builder ID > プロジェクト > AWS アカウント > リージョン > （スタック） > リソース
```

- **AWS Builder ID**：AWS にログインするための個人のアカウント。1 つの Builder ID で、プロジェクトを複数作れる（AWS 設定の「プロジェクト」の画面の「プロジェクトを作成」）。
- **プロジェクト**：新しい登録方式で、開発のための作業場をまとめる単位。AWS アカウントを 1 つ持っている。このサンプルでは「Just Ship It」が 1 つある。
- **AWS アカウント**：リソースを入れる入れ物。持ち主、権限、費用の単位になる。番号（アカウント ID）は 12 桁の数字。
- **リージョン**：AWS のデータセンターがある地域。リソースは、どこか 1 つのリージョンに作られる。新しい登録方式のアカウントは、決まった 1 つのリージョン（このサンプルではシドニー `ap-southeast-2`）だけを使える。
- **スタック**：CloudFormation が 1 つのテンプレートからリソースを作り、集合としてまとめたもの（4 章の「スタックとリソース」）。
- **リソース**：AWS の上に作った個々のもの。Lambda の関数、ロググループ、HTTP API、IAM ロール、S3 バケットなど。

```text
AWS Builder ID
└─ プロジェクト「Just Ship It」
   └─ AWS アカウント
      ├─ リージョン ap-southeast-2
      │  ├─ スタック aws-lambda-minimal
      │  │    ├─ HelloFunction（Lambda の関数）
      │  │    ├─ HelloFunctionLogGroup（ロググループ）
      │  │    └─ ……ほか 4 つ
      │  └─ スタック aws-sam-cli-managed-default
      │       ├─ S3 バケット
      │       └─ バケットのアクセス設定
      └─ （リージョンにもスタックにも属さないリソース：AWS が最初から作った IAM ロール AccountFullAccessRole など）
```

### スタックが括弧付きの理由

SAM や CloudFormation で作ったリソースは、すべてどれかのスタックに属する。このサンプルで作ったリソースに限れば、「リージョン > スタック > リソース」で考えられる。ただし、スタックは必須の段ではない。

| | 「リージョン > スタック > リソース」で合うか |
|---|---|
| SAM や CloudFormation で作ったリソース | 合う |
| コンソールで手で作ったリソース | 合わない。スタックを通らず、リージョンの直下にある |
| AWS が最初から作ったもの（`AccountFullAccessRole` など） | 合わない。どのスタックにも属さず、リージョンにも属さない（IAM ロールのため） |

スタック自体も、リージョンに属するリソースの 1 つ（CloudFormation のリソース）。IAM ロールは例外で、リージョンに属さず、アカウント全体で 1 つのリソース。スタックで作った `HelloFunctionRole` も IAM ロールなので、スタックには属するが、リージョンには属さない。

### AWS アカウントは何の単位か

| 単位 | 意味 |
|---|---|
| 持ち主 | リソースはすべて、作ったアカウントのもの。別のアカウントからは、許可しない限り見えない |
| 権限 | 誰が何を操作できるかは、アカウントの中の IAM で決める。`aws login` で使う `AccountFullAccessRole` は、このアカウントの中のリソースをすべて操作できる |
| 費用 | 費用はアカウントごとにまとめられる。クレジットも、このアカウントの使用分から引かれる |
| 名前 | 同じ種類のリソースの名前は、同じアカウントの同じリージョンの中で重ならない |

リソースがどのアカウントとリージョンのものかは、リソースの ID（ARN、Amazon Resource Name）に入っている。ロググループの ARN の例。

```text
arn:aws:logs:ap-southeast-2:<アカウント ID>:log-group:/aws/lambda/aws-lambda-minimal-HelloFunction-...
             ^^^^^^^^^^^^^^ ^^^^^^^^^^^^^^
             リージョン       アカウント ID
```

ARN にはアカウント ID が入るが、プロジェクトの名前は入らない。

### プロジェクトと AWS アカウントが分かれている理由

プロジェクトと AWS アカウントは 1 対 1 で、使う側から見るとほぼ同じもの。2 つに分かれている理由は、次のように考えられる（AWS の公式の説明ではなく、仕組みからの解釈）。

- AWS アカウントは AWS が始まったときからある仕組みで、権限（IAM）、費用、ARN、制限（SCP）など、すべてのサービスがアカウント ID を前提に作られている。
- プロジェクトは、新しい登録方式（2026 年 9 月から）で、既存のアカウントを包む外側の枠として加わった。
- プロジェクトには、アカウントにない情報が付く。チームメンバーとの共有、Free プランとクレジット、リージョンの制限など。
- 「高度な機能をアクティブ化する」と、中のアカウントは従来のアカウントと同じ扱いになる。そのときも同じアカウントが使われ続けるので、作ったリソースはそのまま残る。

AWS の各サービスから見える単位は AWS アカウントで、プロジェクトは人が管理するための枠。

## 8. 用語集

手順書（[getting-started.md](getting-started.md)）に出てくる AWS の言葉をまとめる。

| 用語 | 説明 |
|---|---|
| AWS（Amazon Web Services） | Amazon のクラウドサービスの総称。Lambda、API Gateway などのサービスの集まり |
| AWS Builder ID | ID は Identifier（識別子）の略。新しい登録方式で AWS にログインするための個人のアカウント。登録時に作られる |
| プロジェクト | 新しい登録方式で、作ったリソースをまとめておく単位。1 つのプロジェクトに 1 つの AWS アカウントが入っている。登録すると最初のプロジェクトが自動で作られる。1 つの AWS Builder ID で、プロジェクトを複数作れる。従来の登録方式にはプロジェクトという単位はなく、登録すると AWS アカウントが 1 つ作られ、リソースはそこに直接置く |
| AWS Settings | プロジェクトの管理、MFA、支払い方法などを設定する画面（<https://settings.aws.com>）。コンソールのホームの「プロジェクト管理」からも開ける |
| リージョン | AWS のデータセンターがある地域。新しい登録方式では、プロジェクトのリージョンが連絡先の国によって自動で決まる（米国東部（オハイオ）`us-east-2`、欧州（ストックホルム）`eu-north-1`、アジアパシフィック（シドニー）`ap-southeast-2` のどれか）。この手順書では例として `ap-southeast-2` を使う |
| IAM（Identity and Access Management） | AWS の利用者と権限を管理するサービス。「誰が」「何をしてよいか」を決める。このサンプルでは、Lambda が動くための権限（IAM ロール）を SAM が自動で作る |
| Lambda | 関数（プログラム）を置いておくと、呼ばれたときだけ実行するサービス。サーバーの管理が要らない（意味は 1 章の「『サーバーの管理が要らない』の意味」にある）。実行した回数と時間に応じて課金される |
| API Gateway（正式な名前は Amazon API Gateway） | インターネットからの HTTP リクエストを受け付けて、Lambda などに渡すサービス。このサンプルでは「HTTP API」という種類を使う。API は Application Programming Interface の略で、プログラムどうしがやり取りするための窓口。HTTP は Hypertext Transfer Protocol の略で、Web でデータをやり取りするときの決まり。AWS のサービスには「Amazon」か「AWS」で始まる正式な名前があり、普段は頭を省いて呼ぶ（AWS Lambda、AWS CloudFormation、Amazon CloudWatch など）。API Gateway も同じ |
| CloudWatch Logs | プログラムのログ（`print` の出力やエラー）を保存するサービス |
| S3（正式な名前は Amazon S3。Simple Storage Service の略） | ファイルを保存するサービス。ファイルを入れる入れ物を「バケット（bucket）」と呼ぶ。このサンプルでは、`sam deploy` がコードの zip とテンプレートを置く場所として使う。バケットの扱いは 9 章にある。「3」はバージョンや番号ではなく、**S**imple **S**torage **S**ervice の S が 3 つ並ぶことを表す（S1、S2 というサービスはない）。仮想サーバーの EC2（**E**lastic **C**ompute **C**loud、C が 2 つ）も同じ付け方 |
| CloudFormation | 作りたいリソース（Lambda、API Gateway など）を「テンプレート」に書くと、その通りにまとめて作るサービス。テンプレートは、YAML か JSON の形式で、リソースの種類と設定を書いたファイル（このサンプルでは `template.yaml`）。まとめて作ったものを「スタック」と呼び、スタックを削除すると中身もまとめて消える。このようにインフラをファイル（コード）で管理する方法を IaC（Infrastructure as Code）と呼ぶ。手で作る場合との違いは 4 章の「手でリソースを作る場合との違い」にある |
| リソース | AWS の上に作った個々のもの（Lambda の関数、ロググループ、HTTP API など） |
| スタック | CloudFormation が 1 つのテンプレートからリソースを作り、集合としてまとめたもの。このサンプルでは `template.yaml` から `aws-lambda-minimal` というスタックが作られる。リソースとの違いは 4 章の「スタックとリソース」にある |
| デプロイ | プログラムと、それが動くための仕組み一式（Lambda、API Gateway など）を AWS 上に用意し、インターネットから呼び出せる状態にすること。このサンプルでは `sam deploy` で行う。ビルドしたものを S3 に置き、CloudFormation が `template.yaml` どおりにリソースを作る（または更新する）。できた API の URL は公開され、URL を知っていれば誰でも、どの端末からでも呼び出せる |
| SAM（Serverless Application Model） | CloudFormation のテンプレートを Lambda 向けに短く書け、ビルドからデプロイまでをコマンドでまとめて行える道具で、リソースを実際に作るのは CloudFormation。AWS が開発しているオープンソース。CloudFormation の書き方を短くした書式（このリポジトリの `template.yaml`）と、ビルドからデプロイ、削除までをまとめて行うコマンド（`sam`）の 2 つからなる |

プロジェクト、AWS アカウント、リージョン、スタック、リソースの入れ子の関係は、7 章にある。

## 9. SAM 用の S3 バケット

`sam deploy` は、ビルドしたコード（zip）とテンプレートを、SAM 用の S3 バケットに置いてから、CloudFormation にリソースを作らせる。手順書 10 章の後片付けで、このバケットの扱いが問題になる。

### バケットとは

S3 は Amazon Simple Storage Service の略で、ファイルを保存するサービス。バケット（bucket）は、S3 で、ファイルを入れる一番外側の入れ物を指す。

| 用語 | 意味 | パソコンでたとえると |
|---|---|---|
| バケット（bucket） | ファイルを入れる、一番外側の入れ物 | ドライブ（外付けの HDD など 1 台） |
| フォルダ（プレフィックス） | バケットの中の区切り | フォルダ |
| オブジェクト | 中に入っている 1 つ 1 つのファイル | ファイル |

- バケットの名前は、世界中のすべての AWS の利用者の間で重なってはいけない。SAM のバケットの名前が `aws-sam-cli-managed-default-samclisourcebucket-` の後ろにランダムな文字列が付いた長い名前なのは、このため。
- バケットごとに、どのリージョンに置くか、誰が読めるかなどを設定する。
- S3 の「フォルダ」は、正式には「プレフィックス」と呼ぶ。ファイル名の頭に付いた `aws-lambda-minimal/` を、画面上でフォルダのように見せているもの。`samconfig.toml` の `s3_prefix` の prefix は、このことを指す。

### `sam delete` でバケットが残る理由

SAM 用の S3 バケットは、SAM アプリごとではなく、1 つのリージョンに 1 つだけ作られる。そのリージョンでデプロイする SAM アプリは、すべて同じバケットに、アプリごとにフォルダを分けてファイルを置く。たとえば、このサンプルのほかにアプリ B も同じリージョンにデプロイした場合は、次のようになる。

```text
S3 バケット（aws-sam-cli-managed-default のもの）
├─ aws-lambda-minimal/   ← このサンプルのファイル
└─ app-b/                ← アプリ B のファイル
```

このサンプルの `sam delete` で消してよいのは、このサンプルのものだけ。

| 消すもの | 消してよいか |
|---|---|
| スタック `aws-lambda-minimal` | よい（このサンプルだけのもの） |
| フォルダ `aws-lambda-minimal/`（`sam delete` の 2 つ目の質問） | よい（このサンプルだけのもの） |
| バケットそのもの | よくない。アプリ B のファイルも一緒に消える |

そのため、`sam delete` はバケットを消さない。バケットはスタック `aws-sam-cli-managed-default` の中のリソースなので、このスタックも消さない。ほかに SAM アプリがなければ、手順書 10 章の手順で消しても困ることはない。消さずに残した場合、次の `sam deploy` でそのまま使われる。消した場合は、次の `sam deploy` で SAM がもう一度作る。

### 残した場合の費用

スタックとバケットは、あるだけでは費用がかからない。費用がかかるのは、バケットの中のファイル。

| もの | あるだけで費用がかかるか |
|---|---|
| スタック `aws-sam-cli-managed-default` | かからない（CloudFormation は、スタックを持っているだけでは料金がかからない） |
| S3 バケット（入れ物そのもの） | かからない |
| バケットの中のファイル | 保存している量に応じてかかる |
| バケットのアクセス設定（ポリシー） | かからない |

`sam delete` の 2 つ目の質問に `y` と答えると、このサンプルのファイルは消える。ただし、このバケットはバージョニングが有効なので、消したファイルの古いバージョンが残り、保存料金の対象になることがある。このサンプルの量では数 KB から数 MB で、料金はほぼゼロ。Free プランでは請求は発生せず、かかった分はクレジットから引かれる。

### バケットが空でないと、スタックを削除できない

スタックを削除すると、中の S3 バケットも削除される。ただし、バケットが空であることが条件。

| バケットの状態 | スタックを削除すると |
|---|---|
| 空（古いバージョンも含めて何もない） | バケットも一緒に消える |
| 中にファイルが残っている | バケットを消せず、スタックの削除が失敗する（`DELETE_FAILED`） |

AWS は、中身が入った S3 バケットの削除を受け付けない。CloudFormation もこの決まりに従うので、中身を消してからバケットを削除するようなことはしない。手順書 10 章の手順で先にバケットを「空にする」のは、このため。

SAM CLI 1.167.0 のソースで、このスタックのテンプレートを確かめた結果は次のとおり。

- バケットに、スタックを消しても残す設定（`DeletionPolicy: Retain`）は付いていない。そのため、空であればスタックと一緒に消える。
- バージョニングが有効（`VersioningConfiguration: Enabled`）になっている。そのため、画面で空に見えても、消したファイルの古いバージョンが残っていると空にならない。

S3 の画面で、バケットを「空にする」の後に「削除」まで行った場合も、その後に CloudFormation でスタックを削除すると、失敗せずに終わった（2026-10-20 に実機で確認）。CloudFormation は、すでにないバケットを消えたものとして扱う。ただし、バケットだけを消してスタックを残すと、次の `sam deploy` が、もうないバケットにファイルを置こうとして失敗する。

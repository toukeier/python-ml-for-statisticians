# 統計家のPython機械学習（note連載）ノートブック集

統計学を武器に、Pythonで機械学習を学ぶnote連載「統計家のPython機械学習」全10回の記事用ノートブックです。
各ノートブックは記事の Step ごとにセルを分けてあります。バッジを押すと Google Colab で開きます。

| 回 | タイトル | Colab |
|---|---|---|
| 第1回 | 生データが読み込めない・数値にならないときの対処法：文字コード、全角半角、欠測コード | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/toukeier/python-ml-for-statisticians/blob/main/notebooks/ep01.ipynb) |
| 第2回 | その横持ち変換、未来の情報が混ざっていませんか？ 縦持ちデータ集約の落とし穴 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/toukeier/python-ml-for-statisticians/blob/main/notebooks/ep02.ipynb) |
| 第3回 | 「再入院を減らしたい」を問いに翻訳する方法：目的変数・予測時点・出力の決め方 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/toukeier/python-ml-for-statisticians/blob/main/notebooks/ep03.ipynb) |
| 第4回 | 予測モデルの評価指標はどう選ぶ？ AUC・キャリブレーション・決定曲線の使い分け | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/toukeier/python-ml-for-statisticians/blob/main/notebooks/ep04.ipynb) |
| 第5回 | 予測モデルの性能はどう確かめる？ 説明と予測の違いから考える交差検証の使い方 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/toukeier/python-ml-for-statisticians/blob/main/notebooks/ep05.ipynb) |
| 第6回 | Rのglm()とPythonで係数が合わないのはなぜ？ ロジスティック回帰と正則化の使い分け | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/toukeier/python-ml-for-statisticians/blob/main/notebooks/ep06.ipynb) |
| 第7回 | 交互作用を自動で見つける：統計家のための決定木とランダムフォレスト入門 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/toukeier/python-ml-for-statisticians/blob/main/notebooks/ep07.ipynb) |
| 第8回 | 欠測を捨てずに予測に使う：統計家のためのXGBoost入門 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/toukeier/python-ml-for-statisticians/blob/main/notebooks/ep08.ipynb) |
| 第9回 | 高い予測精度が得られたときには要注意：データリークの見つけ方と入れ子の交差検証 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/toukeier/python-ml-for-statisticians/blob/main/notebooks/ep09.ipynb) |
| 第10回 | 論文でよく見るあの図は何を示している？ 機械学習の変数重要度・SHAPの読み方と統計モデルとの使い分け | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/toukeier/python-ml-for-statisticians/blob/main/notebooks/ep10.ipynb) |

## 使い方

1. 上のバッジを押して、Google Colab でノートブックを開きます（Google アカウントでのログインが必要です）。
2. 上のセルから順に、Shift+Enter（または左の ▶）で1つずつ実行します。
3. 書き換えた内容を残したいときは、「ファイル」→「ドライブにコピーを保存」で自分の Google ドライブに保存します。

## データについて

使うデータは、すべて乱数で作った架空の病院データです（各ノートブックの Step 0 で作ります）。実在の患者・病院とは関係ありません。

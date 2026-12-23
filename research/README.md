# Qwenslator 研究報告

[総括](summary.md) ｜ [構成別の比較実験](architectures.md) ｜ [プロジェクト概要](../README.md)

日本語に紛れた外国語を直すとき、どこまでモデルに書き換えを任せられるかを調べた。最大の課題は、同じ英単語でも文脈によって訳すべき場合と残すべき場合があることだった。

たとえば「設定を save する」は「設定を保存する」と直したい。一方、「関数名は `save` です」の `save` は、訳すと何を指していたかが分からなくなる。

英語16語を使った試験で、7Bを中心とする方式は、維持問題32例のうち正解が5例だった。そこで、1.5Bが明示的に維持を求めた箇所を編集対象から外すと、維持の正解は24例に増えた。翻訳の正解数はどちらも32例中21例だった。

## 研究の流れ

- <a id="models"></a> **1**　[モデルの選定と評価方針](models.md)

- <a id="deqwen"></a> **2**　[DeQwen から始まった日本語校正の実験](deqwen.md)

- <a id="context"></a> **3**　[文脈と表記で書き換え方は変わるか](context.md)

- <a id="training"></a> **4**　[教師モデルの判断と小型モデルの追加学習](training.md)

- <a id="voting"></a> **5**　[複数モデルの一致を採用条件にするとどうなるか](voting.md)

- <a id="reverse"></a> **6**　[辞書による置換と逆変換](reverse.md)

- <a id="local"></a> **7**　[全文を書き直す代わりに、変更箇所を限定する](local.md)

- <a id="more"></a> **8**　[学習例の再利用と7Bへの問い合わせ](more.md)

- <a id="ranker"></a> **9**　[Qwenslator Ranker による訳語候補の順位付け](ranker.md)

- <a id="generation"></a> **10**　[全文生成と部分訳を同じ構成で試す](generation.md)

- <a id="size"></a> **11**　[軽量化とローカル推論](size.md)

- <a id="summary"></a> **12**　[総括　どこまで自動で校正できたか](summary.md)

## 構成から探す

[DeQwen Guard は何を見つけようとしたか](guard.md) ｜ [DeQwen Advisor で校正案を選ぶ](advisor.md) ｜ [全文を書かせるか、置換箇所だけを返させるか](patch.md) ｜ [4系統の専門家を必要な順に呼ぶ](experts.md) ｜ [一つの案を選ぶか、良い箇所を組み合わせるか](parts.md) ｜ [生成する範囲を狭める二つの試み](retry.md)

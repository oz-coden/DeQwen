# Qwenslator

日本語に混じった英語や中国語を直すとき、専門用語やコードまで書き換えずに済むか。小型言語モデルの追加学習、複数モデルの合議、辞書を使った訳語選択を試しました。現在は開発を休止しています。

[研究報告を読む](research/README.md)

## 主な結果

**訳すか残すかをどう決めるか。** 英語16語を使い、同じ語を訳す文とそのまま残す文を用意しました。7Bを中心に訳を提案し、1.5Bが明示的に維持を指示したときだけ変更を止めると、翻訳の正解数を保ちながら、原文を維持できた件数が増えました。

| 方式 | 翻訳 | 原文維持 |
| --- | ---: | ---: |
| 7Bを中心に訳を提案 | 21/32 | 5/32 |
| 大文字始まりを一律に保護 | 11/32 | 19/32 |
| 1.5Bの維持指示を反映 | 21/32 | 24/32 |

**多数決では何を見送るか。** 別の試験で、要修正19文のうち単独モデルが正しく直せたのは10文でした。3モデル中2票以上の一致を求めると、修正を試みたのは1文だけで、残り18文はそのままでした。

**部分訳の改善は全文にも及ぶか。** LoRAによる追加学習で0.5Bと1.5Bの両方が部分訳で改善しました。一方、全文修正と原文維持では改善が見られませんでした。

## 研究報告の目次

- [モデルの選定と評価方針](research/README.md#models)
- [実験の発端と人手レビュー、Cosemanticへの派生](research/README.md#deqwen)
- [LLM-jpを含む4モデルの比較と学習条件](research/README.md#training)
- [多数決で見送った修正](research/README.md#voting)
- [辞書を逆向きに使った学習例の作成](research/README.md#reverse)
- [訳す箇所の選び方と原文の保護](research/README.md#local)
- [Qwenslator Rankerによる候補の順位付け](research/README.md#ranker)
- [全文生成と部分訳の比較](research/README.md#generation)
- [軽量化と結論](research/README.md#size)

## [別冊　校正システムの構成と比較実験](research/architectures.md)

校正案を人が確認する DeQwen Guard から、複数の案の良い箇所を組み合わせる部分合議まで、構成図と実験結果をまとめました。

- [Guard の警告と Advisor の候補選択](research/architectures.md#guard)
- [6モデルで比べた全文生成と差分生成](research/architectures.md#patch)
- [4系統の専門家を呼ぶ順序と打ち切り条件](research/architectures.md#experts)
- [部分合議・学習型の採点・係り受けの検査](research/architectures.md#parts)
- [一語だけの逆変換と中国語の再翻訳](research/architectures.md#retry)

## おわりに

最初は、日本語の回答に時々混ざる外国語を、ちょっと直したかっただけでした。

ところが、校正を自動化するために、私自身が原文と校正案をひたすら読み比べることになりました。これが一番きつかったです。どうにかこの作業も自動化できないかと考えた結果、文章の意味が変わっていないかを判定する [Cosemantic](https://github.com/oz-coden/Cosemantic) という別のプロジェクトまで始めていました。

**今回の教訓は、個人でLLMの追加学習に気軽に手を出してはいけない、ということです。もう懲り懲りです。**

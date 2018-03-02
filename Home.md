## 機械学習系の記事をメモ

### 欠損値の処理

*[実例を交えて処理方法でどのようにオッズ比が変化するかを検証](https://academic.oup.com/aje/article-abstract/187/3/568/4642951?redirectedFrom=fulltext)

### 評価指標

#### キャリブレーション
分類ではなく、出力される確率値を利用したい場合はキャリブレーションが必須である。

* [キャリブレーションの説明が明快](https://jp.corp-sansan.com/blog/2018/02/monotonic_constraints.html)
* [scikit-learnの解説](http://scikit-learn.org/stable/modules/calibration.html)
* [SOの記事（caretを利用）](https://stackoverflow.com/questions/28357390/calculate-model-calibration-during-cross-validation-in-caret)

#### Brierスコア
予測を行う際、出力した確率値がどの程度予測結果（0か1）に近かったかを評価できる。

* [Brierスコアの説明が直感的](https://www.dpac.dpri.kyoto-u.ac.jp/thorpex/activities/20051119/slides/yamaguchi.pdf#page=16)
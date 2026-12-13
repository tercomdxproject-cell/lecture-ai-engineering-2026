# 第8回 解答

## 演習

<!-- 終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1〜3 の判定（合格／不合格）：
|step|合否|
|---|---|
|step1|合格|
|step2|不合格|
|step3|合格|

- STEP 2 で不合格になった原因（run の比較とトレースから分かったこと）：
2つの run で値が違った条件は instructions_sha だけだった。
search_materialsで検索結果に根拠（ページ）が存在するが、回答の出典がない。
そのため、見直す場所は回答を作る側で、原因は出典の指示を消したこと

- 気づき・疑問：MLFlowで細かくtraceできる点は大変便利。ただ、実運用時、大量のアクセスがある中でMLFlowでどこまで追跡できるかが気になった。


## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：モデルを予備䛾モデル（gemini-3.1-flash-lite）に変更
- 結果：
 - 変化を見る：「ベースラインから変わったもの: モデル」の表示あり
 - 比べる1：「集計」を確認、大きな変化なし。質問の平均解答時間だけ「 1回の質問の時間: 平均 6.0 秒・中央値 5.5 秒・最大 18.5 秒（ベースライン 平均 2.6 秒）」となったが、レート制限のため
 -  比べる2：MLFlowで確認
  - requests_per_question：ほぼ変化なし
  - トークン数：inputが1:2、outputが1:3で、gemini-3.1-flash-liteの方が多いが、５回実施していることを鑑みると低コスト
  - model_version：gemini-3.5-flash-liteとgemini-3.1-flash-lite
- 気づき・疑問：MLFlowでトークン数も確認できることは、品質ゲートの構造検討や見積もりに有用と考える。


- 取り組んだレベル：実装
- やったこと：回答に書いた「第N回・PDF p.N」のページが、その質問で検索したページに本当に含まれているか（検索していないページを出典にしていないか）を確かめるルールをゲートに追加
- 結果：
 - uv run python -c "from app.gate import check_answer; print(check_answer('固定します（第2回・PDF p.52）', ['search_materials'], [], 2, {(2, 52)}))"
 {'citation': True, 'searched': True, 'no_search_error': True, 'expected_lecture': True, 'cited_pages_retrieved': True}
 - uv run python -c "from app.gate import check_answer; print(check_answer('固定します（第2回・PDF p.99）', ['search_materials'], [], 2, {(2, 52)}))"
 {'citation': True, 'searched': True, 'no_search_error': True, 'expected_lecture': True, 'cited_pages_retrieved': False}
 -  退行ケースの確認： 退行ケースの合格率: 1.00（ベースライン 1.00 ± 0.00）
- 気づき・疑問：ゲートに追加した動作が上手くいっているかは、MLFlowでは確認できないため、上記のような確認方法の設定が個別に必要


- 取り組んだレベル：基礎 / 実装 / 発展
- やったこと：
- 結果：
- 気づき・疑問：
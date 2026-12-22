# SSR強制昇格ガチャ演出プロンプト・テンプレート（トラン公開版）

元ネタ: みねのじさん（@minenoji_00）がXで配布していたMuse動画プロンプト（2026-12-19）。
自分のキャラで v1〜v5 まで実際に生成し、第三者モデルに同じ物差しで採点してもらいながら
（82点 → 85点 → 90点）、効いた要素だけを残した汎用テンプレートです。
完成版は v4（v5の編集上積み版は「カットの繋がりが薄くなった」と判定して不採用）。
v1.1（2026-12-20）: テンプレ単体の再現テストで「最終画が突き出しポーズの続きにならない」弱点が2テイクとも出たため、最終画＝最後のポーズそのものである旨を本体プロンプトと基準③へ明記。
v1.2（2026-12-22）: 「作品発表」で えむい さんからもらった実測意見3点を採用（落胆区間の光の禁則を別行で明記／繋ぎモチーフは位置と大きさまで固定／最終画は動きを止めて保持を明記）。あわせて「固有アクションは1個に絞ってビート分解」をチェックリストへ明記。

## ① 入力欄（ここだけ埋めれば誰のキャラでも使えます）

```
キャラ名（英字・最終画の文字用）：[NAME]
性格キーワード：[]
テーマカラー：[]
差し色：[]
モチーフ（2つまで）：[]
瞳の色：[]
固有アクション（3〜4ビートに分解して）：[]
背景の固定3要素：[]
参照イラスト：そのキャラの正本イラストを必ず添付すること
```

記入例（トラン）:
```
キャラ名：TRAN
性格：元気・やんちゃ・自信家
テーマカラー：赤×黒
差し色：金と青（リボン）
モチーフ：肉球と太陽
瞳の色：オレンジ
固有アクション：着地スライド → 顔アップ → 赤い帯で肉球紋を形成 → 右手の肉球ポーズをカメラへ
背景の固定3要素：召喚空間／魔法陣／緋色の太陽円盤
```

## ② 固定の本体プロンプト（英語・このまま貼れます）

```
Create a 15-second, 16:9 anime gacha SSR forced-upgrade cutscene for [NAME].
Use the attached reference as the exact character design. Never redesign or mirror.
Character: [PERSONALITY]. Theme colors: [COLORS]. Motifs: [MOTIFS].

0-2.5s Summon: floating cards with NO text on them, one silver card chosen, shows only a pure black silhouette with no eyes, no face, no colors.
2.5-4.5s Low-rarity hold: camera LOCKED, completely still and silent. No cracks, no glow, no anticipation. The viewer must believe it ended in disappointment.
Separate rule for this segment: absolutely no light, glow or strong theme-color emission from the upgrade side appears here; keep the color temperature low and muted for the whole segment, and release everything at once in the cut that follows.
4.5-6.8s Anomaly: ONE dry knock, cracks spread on the OPAQUE card, and ONE eye in [EYE COLOR] opens through a narrow physical crack only. Rest of the face stays hidden behind the fragments. 0.2s of silence at the end.
6.8-7.3s The character breaks out from INSIDE herself, shattering the card with her own shoulder and arm.
7.3-12.5s Signature action: one pose per beat, background fixed to only 3 elements ([BACKGROUND 3 ELEMENTS]) in every cut, cuts land on sound-effect beats, the lead hand never switches, no spinning, and the connecting motif keeps the same position and the same size in every cut, acting as a fixed anchor: [SIGNATURE ACTION in 3-4 beats].
12.5-15s Final key visual already complete at 12.5 and held to the end: bottom-left gold holographic text "SSR" / "[NAME]", with safe margins from all frame edges. The final key visual IS the last signature-action pose: the camera pulls back from that exact held pose into the final visual without the character changing pose, and in the final visual all motion is frozen in that pose and held completely still.
Sound: effects only. No music, no dialogue, no narration, no subtitles.
```

固有アクションのビート設計のコツ:
- 1カット1ポーズ。顔全体でなく目・手・笑顔と部品ごとにビートを分ける
- 各ポーズの直前にカメラが5〜10%だけプッシュインして溜めを作り、本動作の後に少し引く
- 手がレンズを覆う瞬間（オクルージョン）をカットの橋渡しに使えると繋がりが強くなる
- 手の見せ場は数値で指定する（フレーム高さの60〜80%、指先は顔の2.5〜3倍、24mm相当の遠近誇張。ただし顔は手の横に完全に見せる）

## ③ 制作チェックリスト（実測で学んだこと）

テイク選別の3基準:
1. 4.5秒まで異変なし（シルエットに目・顔・色が出ていない、赤光なし）
2. 片目以外が隠れている（カード全面が顔イラスト化していない）
3. 突き出す手が最終画まで同じ（左右の入れ替わり・解除して突き直しがない）＋最終画はその突き出しポーズの続きであること（新しい全身ポーズに切り替わっていたら不合格。v1.1でプロンプト本体に明記済み）

v1.2で足した実測メモ（作品発表で えむい さんからもらった意見を採用）:
- 落胆区間は「光の禁則」を秒数指定とは別の行で持つ（昇格側の光・テーマカラーの強い発光は一切なし、色温度も落としたまま。切り替わりのカットで一気に返すと跳ねる）
- 繋ぎのモチーフは形だけでなく位置と大きさまで全カットで固定すると、アンカーとして強くなる
- 最終画は「動きを止めて少し保持」を明記すると、サムネイルにできる一枚が必ず残る
- 固有アクションは1個に絞ってビートに分解する（2個入れると両方溶けやすい）

編集で確定させてよいもの（生成が苦手で、編集が勝つ領域）:
- 静止と無音: 落胆区間は静止画フリーズ＋音声ミュートで確定できる
- 突破直前の0.2秒無音: ミュートスライスで作れる
- 最終画の保持: 完成フレームをフリーズして 12.5〜15.0 秒フル保持にする

編集で誤魔化してはいけないもの（生成側の文法で作る）:
- カットの繋がりは、合成カバーや並べ替えや疑似ズームアウトでは生成の連続感に勝てない（v5で実証・不採用）
- 繋がりは「背景の固定・共通モチーフ（色の帯や紋）の継続・効果音の拍同期」で生成側に作らせる

その他:
- 秒単位のタイミング指定は生成モデルの内部時計が前倒し・後倒しすることがある。前提として「選別＋編集リタイム」を工程に入れる
- キャラ固有の禁止要素は明記する（例: トランは「尻尾なし」。テイク選別で実際に却下理由になった）
- 採点・批評は第三者モデルに同じ物差しで見せると、制作側の自己判定の甘さ（例: 手の大きさ、回転回数）を実測で覆してくれる

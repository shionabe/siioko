# 04 カメラ・光・演技の辞書（コードで選ぶ）

ショットの大きさ・アングル・カメラの動き・構図・レンズ・照明・ルック・演技・つなぎを、**短いコード**で呼べるようにした辞書です。
あなたは「S-CU ＋ A-LOW ＋ M-PUSHIN」のようにコードで選ぶだけ。Claude がそれを場面の英語に直してプロンプトに入れます。

ここに載せたのは代表です。足りないものは、同じ形（コード・名前・感じさせること・英語・AI の注意）で足していけます。

---

## 1. 使い方は2つ

### 1-1. リストから選ぶ
1. 台本の1拍ごとに「見ている人に何を感じてほしいか」を1語で（孤立・決意・恐怖・解放…）
2. この章の**2節（逆引き）**で、その気持ちの A（映画の定石）と B（見慣れない視点）を見る
3. この章の3節（分類ごとの表）でコードの意味と注意を確かめ、組み合わせを選ぶ
4. 1行の形で書く：`S-… ＋ A-… ＋ L-… ＋ M-… ／ E-…＋E+… ／ Li-…`

### 1-2. 頭の中の画を話してもらって、コードに直す
あなたが「こんな画」と言葉で話し、Claude がコードに直して確かめます。
| あなたの言葉 | Claude が直したコード |
|---|---|
| 「床すれすれから見上げて、天井が高く見える感じ」 | `A-WORM ＋ L-WIDE ＋ M-TILT` |
| 「物陰からこっそり撮ってるみたいに」 | `C-PEEP ＋ L-TELE ＋ M-HANDHELD` |
| 「ぐっと顔に寄って、ここが大事って分かる」 | `S-CU ＋ M-PUSHIN`（何に反応して寄るかも書く） |
| 「ひとりぼっちで、部屋が広すぎる」 | `S-VWS ＋ A-HIGH ＋ C-NEGSPACE ＋ M-STATIC` |
| 「もっと暗く、ランプだけ」 | `Li-PRACTICAL ＋ Li-ROOMLOW` |
- 直したら「〇〇ですね」とコードで返し、合っているかを聞く
- あなたが言葉で直したとき（「もっと寄って」「暗く」）も、近いコードに置き換えて確かめる
- **あなたが何も言わなかった所は、Claude が辞書から決めて書く**（毎回聞かない）。決めたものは表にコードで残す

---

## 2. 逆引き：気持ち → コード

| 気持ち | A＝映画の定石 | B＝見慣れない視点 |
|---|---|---|
| 孤立・取り残される | `S-VWS ＋ A-HIGH ＋ M-PULLOUT ＋ C-NEGSPACE` | `A-TOP` |
| 気づき・決意 | `S-MS ＋ M-PUSHIN` | `A-OBJECT ＋ M-PUSHIN` |
| 迫力・強さ・英雄 | `S-WS ＋ A-LOW ＋ M-ARC ＋ L-WIDE` | `A-WORM` |
| 驚き・荘厳（大きな物の前） | `S-VWS ＋ A-LOW ＋ M-TILT` | `A-WORM ＋ C-SMALL` |
| 小ささ・無力 | `S-VWS ＋ A-HIGH ＋ M-STATIC` | `A-TOP` |
| 不安・何かがおかしい | `Li-ROOMLOW ＋ C-OCCLUDE ＋ M-PUSHIN` | `A-DUTCH` |
| 緊張・追いつめられる（会話） | `A-OTS ＋ M-ARC` | `S-ECU`（目だけ） |
| パニック・混乱 | `L-WIDE ＋ M-HANDHELD` | `A-POV` |
| 落ち着き・支配している人 | `M-STATIC ＋ C-SYM` | `A-LOW ＋ M-STATIC` |
| 親密・恋 | `A-OTS ＋ S-CU ＋ L-SHALLOW ＋ Li-SOFT` | `A-POV` |
| のぞき見・見られている恐怖 | `L-TELE ＋ C-OCCLUDE ＋ M-STATIC` | `C-PEEP ＋ A-OBJECT` |
| 謎・この物は大事 | `S-INSERT ＋ M-PUSHIN ＋ M-RACK` | `A-OBJECT` |
| 衝撃・クライマックスの顔 | `T-LEONE ＋ S-ECU` | `M-SLOWSEG ＋ M-ARC` |
| 強調・笑い | `M-CRASHZOOM ＋ T-SMASH` | `M-WHIP` |
| 解放・スピード・気持ちいい | `M-TRUCK ＋ M-ARC ＋ L-WIDE ＋ E-JOY` | `S-EWS` |
| 発見・明かす | `T-REVEAL ＋ M-PUSHIN` | `A-POV ＋ T-EYELINE` |
| 二面性・秘密 | `Li-SPLIT ＋ C-FRAME` | `Li-SILHOUETTE` |
| 美しく見せる（顔の寄り） | `L-PORTRAIT ＋ Li-SOFT ＋ S-CU` | `Li-BACK` |
| 重み・絵画のような顔 | `Li-REMBRANDT ＋ Li-PRACTICAL ＋ S-CU` | `Li-SHADOWSIDE` |
| 時間の経過 | `T-MATCH ＋ T-DISSOLVE` | `T-BLACK` |

---

## 3. 辞書（分類ごとの代表）

状態：**確かめた**＝生成で効いた／**定石**＝映画の決まり（まだ自分で確かめていないなら一度試す）／**試す**＝比べてから使う

### S- ショットの大きさ
| コード | 名前 | 感じさせること | 英語の例 | AI の注意 |
|---|---|---|---|---|
| `S-EWS` | 超引き | 場所のスケール・人の小ささ | an extreme wide shot: the landscape fills the frame; she is a tiny figure you could almost miss | 顔が要る場面には使わない |
| `S-VWS` | 場所が主役の引き | 場所は分かるが人はまだ強調しない | a very wide establishing shot: the place itself is the subject; a small figure low in the frame | **「wide shot」と書くと人物が画面いっぱいの全身になる**。very wide＋見下ろし＋手前の物で小さくなる |
| `S-WS` | 全身 | 立ち位置と体の動き | a full-body shot: head to shoes in frame, a little floor below her feet | 空間を見せたいなら S-VWS |
| `S-MS` | 腰から上 | 会話の距離 | a medium shot from the waist up | — |
| `S-MCU` | 胸から上 | 表情と身ぶり | a medium close-up from the chest up | — |
| `S-CU` | 顔の寄り | 感情を近くで | a close-up: her face fills most of the frame | キャラシートだけ渡すと寄れない（シートが全身へ引っぱる）。カットを分けて「画面に見えるもの」で書く |
| `S-ECU` | 部分の大寄り | ここが大事・緊張 | an extreme close-up of her eyes only; the top of the frame cuts her forehead | 1ショットで変えられる大きさは約3倍まで |
| `S-INSERT` | 物の寄り | この物は大事／見ている物 | an extreme close-up insert of the letter on the table, held still for a beat | 物語に関係する物だけ |

### A- アングル・視点
| コード | 名前 | 感じさせること | 英語の例 | AI の注意 |
|---|---|---|---|---|
| `A-EYE` | 目の高さ | 自然・裁かない | the camera at her eye level, level and steady | — |
| `A-LOW` | 煽り | 力・迫力・英雄／悪役 | low angle from knee height looking up at her; the ceiling looms behind her | 人物がまわりより小さいと「荘厳」に変わる |
| `A-WORM` | 地面すれすれ | ドラマチック・見慣れない | the camera lies almost on the floor, tilted steeply up: she stands full-length in the centre and the tall window looms above her | よく出る |
| `A-HIGH` | 俯瞰 | 小ささ・弱さ | seen from high above on the stairs, looking down on her; she is small in the frame | 手前の縁を入れると人物が小さくなる |
| `A-TOP` | 真上 | 突き放した客観 | a straight-down overhead view from directly above her | 安定して出る |
| `A-OTS` | 肩ごし | 関係・話しかけられている側 | over his shoulder: the soft back of his head fills the frame-left quarter; she is sharp beyond | 「右肩越し」でなく**肩が画面のどちらに入るか**で書く。並んで座る2人の肩ごしは撮れない |
| `A-POV` | 主観 | その人の目で一緒に体験 | her own point of view: the camera is her eyes; we look out of her, never at her | **クリップの先頭に置く**。客観の後だと客観に戻る |
| `A-OBJECT` | 物の視点 | SNS で手が止まる | seen from inside the oven, through the glass door, looking out at her face | 実写では置けない場所でも AI なら置ける |
| `A-DUTCH` | 傾き | 不安・怒り | the whole frame tilts about 15 degrees clockwise | 傾けるだけでは不穏にならない。光（部屋を暗く・顔の片側だけ）と組む |

### M- カメラの動き
| コード | 名前 | 感じさせること | 英語の例 | AI の注意 |
|---|---|---|---|---|
| `M-STATIC` | 固定 | 演技に委ねる・冷たい観察 | one continuous locked-off camera, perfectly still for the whole shot | 生成は固定、揺れは編集で足すと安定 |
| `M-PUSHIN` | 寄る | ここが大事・決意 | the camera moves closer toward her face as she reads the last line — a physical move, not a zoom | 「slow push-in」だけにせず、**何に反応して寄るか**を書く |
| `M-PULLOUT` | 引く | 心が離れる・状況を明かす | the camera pulls away from her; she stays still and small as the empty room grows around her | 最後の画面に**見えるものを並べる** |
| `M-TRUCK` | 横移動 | 並走・速さ | the camera moves sideways with her; the pillars in the foreground slide past while the city behind drifts slowly | 手前と奥がずれる（視差）と本当にそこにいる感じ |
| `M-ARC` | 回り込み | 止まった人物に動き・英雄 | the camera circles halfway around her at the same distance, keeping her in the centre | 超広角＋回り込みは崩れやすい |
| `M-TILT` | 縦に振る | 大きさ・見上げる | the camera tilts up from her boots to her face | — |
| `M-HANDHELD` | 手持ち | 今起きている・パニック | light handheld sway that drifts with a breath, two small bumps, no jitter | 「スマホで撮った」「撮る人」と書くと人やスマホが映る |
| `M-WHIP` | 素早く振る | 勢い・場面の移動 | a fast whip pan blurs across to the next scene | 生成だと崩れやすい → 前後を別に作り、編集でつなぐ（06） |
| `M-CRASHZOOM` | 急に寄るズーム | 驚き・笑い | a sudden crash zoom onto her face, overshoots a little, wobbles and settles | 冒頭のつかみに効く |
| `M-RACK` | ピント送り | 気づいた相手を見せる | focus slides from the curtain edge near the lens to her face behind it | レンズの最短距離より手前に合わせない |
| `M-SLOWSEG` | 秒で区切るスロー | 決めの瞬間・力の大きさ | 0.0–0.8 s normal speed / 0.8–3.4 s slow motion at about a quarter speed / 3.4–5.0 s back to normal speed | スロー中に風・髪・服・顔の揺れを書く。宙で止まる物を1つ決める |

### C- 構図
| コード | 名前 | 感じさせること | 英語の例 | AI の注意 |
|---|---|---|---|---|
| `C-THIRDS` | 三分割 | 自然・安定 | she stands on the left third of the frame | AI は人を大きく描く。のぞき見の画は1マスに小さく |
| `C-3LAYER` | 手前・中・奥 | 奥行き | the stone edge of the stairs in the near foreground, soft; her in the middle ground; the door in the background | 前景がないと紙のように見える |
| `C-FRAME` | 額縁の中の額縁 | 閉じこめる・のぞく | the dark doorframe and the edge of a white curtain cover the left and top of the picture, soft | 額縁は画像でなく文章で |
| `C-NEGSPACE` | 余白 | 孤独・落ち着き | most of the frame is empty dark floor and wall; she is a small figure in the lower left | 角度を増やすと孤独にならない |
| `C-SMALL` | 人を小さく | 空間が主役 | the doorway is three times her height | ％ではなく「何と同じ大きさか」 |
| `C-OCCLUDE` | 手前でさえぎる | のぞき見 | the soft edge of a door covers the frame-left third, out of focus | この一言でよく出る |
| `C-PEEP` | 物陰から盗撮風 | 見てはいけない物を見ている | the camera peeks out from behind a tree trunk; its out-of-focus edge covers the frame-left third, a parked car roof blurs along the bottom edge, and the camera pans a little late | 縁を2つ＋遅れて振る。撮る人・スマホは書かない |
| `C-SYM` | 左右対称 | 支配・儀式・落ち着き | she stands exactly in the centre of the symmetrical hall | — |
| `C-BLOCKING` | 配置図 | 位置がずれない | （図で：05 の配置図） | プロンプトには「Frame-left／Centre／Frame-right」で |
| `C-180` | イマジナリーライン | 切り返しで左右が入れ替わらない | （図で：2人を結ぶ線の片側にカメラ） | カメラはいつも線の片側 |

### L- レンズ・ピント
| コード | 名前 | 感じさせること | 英語の例 | AI の注意 |
|---|---|---|---|---|
| `L-WIDE` | 広角で近く | その場にいる・動きが大きい | a wide lens very close to her, about a metre away | 自撮りに超広角を書かない（黒い縁が出る） |
| `L-NORMAL` | 標準 | 自然 | a normal lens at conversation distance | — |
| `L-TELE` | 望遠で遠く | のぞき見・圧縮 | seen from far away through a long lens; the background is compressed close behind her | 距離の数字より効果の言葉 |
| `L-PORTRAIT` | 顔は中望遠 | 顔が自然できれい | seen from a few metres away through a medium telephoto view: her face keeps its natural proportions | 広角で顔に近いと鼻が大きくなる |
| `L-SHALLOW` | 浅いピント | 人物を切り離す | only her face is sharp; the room behind her dissolves into soft darkness | **ボケは距離に比例**。すりガラス1枚・ボケ玉の壁にしない |
| `L-DEG` | 画角を度数で | 見え方を固定 | a 47° field of view, unchanged for the whole shot | **試す**。目安：24mm≈84°・35mm≈63°・50mm≈46°・85mm≈28° |

### Li- 照明
| コード | 名前 | 感じさせること | 英語の例 | AI の注意 |
|---|---|---|---|---|
| `Li-MOTIVATED` | 光は実際の光源から | 本物の場所 | the window on frame-left is the only source; the frame-left side of her face is lit, her shadow falls toward frame-right | 光源の位置・明るい側・影の向きを**画面の位置で**。機材の言葉は書かない |
| `Li-SHADOWSIDE` | 影の側から撮る | 立体感・シネマティック | the light touches only the thin edge of her face that points toward it; the side of her face toward the camera is in deep shadow | 「shadow side」の言葉は効かない。画面の位置で |
| `Li-PRACTICAL` | 画面の中の光源 | 夜の温かさ | the oil lamp at frame-left is the only real light; a soft pale light the colour of straw and old brass | 火は赤オレンジになりがち → 色補正で |
| `Li-ROOMLOW` | 部屋の光を低く | ムーディ・不穏 | the room rests in a dim tone well below the key; only the deepest corners settle into rich black | 高すぎるとグレーにつぶれる |
| `Li-SOFT` | やわらかい光 | やさしさ・恋 | soft light from a large window, gentle falloff across her face | — |
| `Li-BACK` | 逆光・縁の光 | 分離・神々しさ | the low sun behind her rims her hair and shoulders; her face is in soft shade lit by the pale sky | golden rim light／backlit と書くとギラつく |
| `Li-REMBRANDT` | 頬に三角の光 | 重み・絵画 | light from high on frame-left: the far cheek falls into shadow except for a small triangle of light under her far eye | 型の名前は書かず、光の位置で |
| `Li-SPLIT` | 顔の半分だけ | 二面性 | the light from frame-right cuts her face exactly in half | — |
| `Li-SILHOUETTE` | 影絵 | 正体を隠す・余韻 | she stands against the bright window; her figure reads as a dark shape, the edge of her hair glowing faintly | 画像では silhouette の単語を書かない |
| `Li-HAZE` | 光の中の空気 | 光の出どころが見える | a thin haze hangs inside the window light; dust drifts slowly in it | 部屋が明るくなる → 夜は暗さを点検 |
| `Li-MATTE` | ギラつかせない文（画像だけ） | やわらかい・CG っぽくない | （03 の 3-3 の文） | **静止画だけ**。動画に書くと夜が平らに明るくなる |

### K- ルック（色調のプリセット・例）
| コード | 名前 | 合う場面 | 英語（LOOK の元） |
|---|---|---|---|
| `K-01` | 古い手紙 | 室内の昼・手紙・恋 | Whites are milky cream and bloom gently. Shadows are warm umber and grey-green, never black, and keep their texture. Low saturation: umber, olive, faded ochre, dusty gold. |
| `K-02` | パステル | 花・庭・春夏 | a soft pastel palette: pale cream-blue sky, powdery greens and lilac, gentle diffuse light, low contrast but never grey |
| `K-03` | 火の夜 | 夜の室内・地下・時代もの | Muted earth browns, olive greys and pale highlights; warm tones lean toward straw, honey and old brass; the room dim but readable; only the deepest recesses rich black |
| `K-04` | 南欧の昼 | 海・リゾート・昼 | one sun; a wide tonal range with softly lifted blacks; milky highlights that stay neutral to slightly cool white; warm honey skin and stone; a muted dusty teal sea |
| `K-05` | 劣化した記録映像 | のぞき見・夜の悪ふざけ・防犯カメラ | （生成ではきれいに作り、劣化は編集で：06） |
| `K-GRAIN` | フィルムグレイン | 作り物っぽさを消す | （プロンプトに書かない。仕上げで足す：06） |
- **色は3つに分ける**：①物の色（壁はレンガ色・カーテンはオリーブの緑）と②光（夕方・机のランプだけ）は生成のときに言葉で、③画面全体の色はあとから色補正（LUT）で
- 色の名前だけのルック（teal and orange）・golden・glowing は書かない（全部が同じ色に染まる・ギラつく）
- 色補正では光は作れない。夜・夕日は生成のときに光で作る
- 作品の途中でルックを変えない。新しいルックが決まったら、この表に1行足す

### E- / E+ 演技（表情と書き方）
| コード | 名前 | 英語の例 | AI の注意 |
|---|---|---|---|
| `E-JOY` | 喜び（全開） | her cheeks lift and her eyes crinkle into crescents; a wide, open-mouthed smile; she draws in a deep, happy breath; her shoulders rise | 「smile」だけだと作り笑い |
| `E-SADNESS` | 悲しみ | the inner ends of her brows lift; her eyelids grow heavy; her gaze drops; the corners of her mouth pull down | 涙は E+HOLD で |
| `E-ANGER` | 怒り | her jaw sets, her nostrils flare, her eyes narrow and fix on him; her breath comes short through her nose | — |
| `E-FEAR` | 怖れ | her eyes widen and freeze on the door; her shoulders draw up; she stops breathing for a beat | — |
| `E-GREED` | 欲しくてたまらない | the jewel flashes; her eyes widen; one corner of her mouth pulls up; then she laughs, shoulders shaking | 原因（音と光）→ 目 → 口の端 → 笑い |
| `E+CAUSE` | 原因 → 反応 | because he comes that close, she draws half a step back | 反応に必ず理由を |
| `E+HOLD` | こみ上げる＋こらえる | her eyes stay on the floor; she blinks fast; her jaw tightens; she swallows once | 涙・tears・wet を書かない |
| `E+BODY` | 体で見せる | her weight rests on one leg; the feeling shows in her breathing and small movements of her face | 大きなポーズより体重と息 |
| `E+TASK` | 演技の課題 | DIRECTION: hide her fear. MOTIVE: … GOAL: … OBSTACLE: her hands shake. TACTIC: she grips the cup harder | **試す** |
- 強さは場面の狙いで決める（控えめが正解とは限らない）。「lips part」「smile」だけで書かない
- 待つ・立つだけの人の型（姿勢・手・目線）は 01 の 5-6 と 05 の感情設計の表

### T- つなぎ・リズム
| コード | 名前 | 使う所 | 書き方・注意 |
|---|---|---|---|
| `T-HARD` | ハードカット | 視点の切り替え（標準） | `HARD CUT at exactly 3.2 s`（見出しと本文の両方に秒）。1ショットの長さに決まった秒数はない。見本の動画のテンポを測って決める。目安は1.2〜4秒。長すぎると AI が勝手にカットを入れる |
| `T-SMASH` | 落差のカット | 笑い・衝撃 | 静かな寄り → うるさい引き |
| `T-MATCH` | マッチカット | 形や動きでつなぐ | her hand closes on the cup; HARD CUT to the same hand closing on a door handle |
| `T-EYELINE` | 視線のつなぎ | 「見る」場面 | 見る人の顔 → その目線で見ている物（肩ごし／主観）→ 反応。説明の一文で済ませない |
| `T-REVEAL` | 明かす5拍 | 発見 | ①置く → ②気づく → ③反応に寄る → ④見ている物へ → ⑤新しい気持ちで戻る。小さな遅れが要る |
| `T-LEONE` | 超引き → 頭が切れる寄り | 緊張が上がる | HARD CUT from the very wide view to a tight close-up that crops the top of her head |
| `T-DISSOLVE` | ディゾルブ | 同じ日の時間経過 | 編集で |
| `T-BLACK` | 黒に落とす | 終わり・昼 → 夜 | 編集で |
| `T-WHIP` `T-FLASH` | 振ってぶらす／白い光 | 勢い・場面転換 | 編集で（06） |

---

## 4. 提案カード（ショットごとに A／B）

| ショット | 気持ち | A＝映画の定石 | B＝見慣れない視点 | 光 | おすすめ |
|---|---|---|---|---|---|
| 3 扉を開けて入る | 期待・これから何かが | `S-WS ＋ A-LOW ＋ M-PULLOUT` ／ `E+BODY` | `A-OBJECT`（店の中のガラスのショーケース越し） | `Li-MOTIVATED`（外の街灯が画面の左） | A。ただし最後の1秒だけ B に切る |
| 4 カウンターの彼が顔を上げる | 気づき | `S-MCU ＋ M-PUSHIN ＋ L-SHALLOW` ／ `E+CAUSE` | `A-OTS`（彼女の肩ごし） | `Li-PRACTICAL`（カウンターのランプ） | B（2人の関係が先に分かる） |

- **どのショットにも A（定石）のコードを1つ以上**。「ゆっくり寄る」だけ・「正面の中くらいの画」だけのショットを作らない
- B は、A を当てたうえで足す（SNS で手が止まる視点）
- 前後のショットとの**落差**を確かめる（引き → 寄り、俯瞰 → 煽り、固定 → 動く）。同じ形が3つ続いたら直す
- やりすぎない：孤独は角度を増やさず1つで。意味のない寄りは入れない
- できればショットごとに見本（参考の映画・CM の何分何秒・何を取るか）を1つ付ける。文字だけだと選びにくい人には、見本の画像を並べる
- カメラは**3つに分けて**書く：ショット（大きさ・アングル・位置）／レンズ（焦点距離・ピント）／カメラワーク（動き・速さ・何に反応して動くか）。05 のコンマ秒の表の列と同じ
- 力・能力の場面は3ショットの型：原因（`S-MCU`）→ 力の元の寄り（`S-ECU`）→ 結果（`A-OTS` で相手ごしに）
- あなたは「A」「B」「M-TRUCK → M-ARC」のようにコードで答えるだけでよい

---

## 5. プロンプトの言葉への直し方（注意）

- 辞書の英語は**そのまま貼らない**。人物・場所・光源の名前に置き換える（the window → the bakery window on frame-right）
- 大きさは「wide shot」でなく、**何が見えるか**で（三階分の窓・扉の上の看板・足元の2メートルの床）。％は効かない
- 光は**画面の上の位置**で：光源の位置・明るい側・影の向き
- カメラの動きには理由。パンは「背景がどちらへ流れるか」、引きは「下の縁から何が入ってくるか」で書く。数値（距離・速さ）は1ショットに2つまで（最初と最後）
- 左右は**カメラから見た画面の左右**（frame-left／frame-right）。人物から見た左右で書かない
  - こちらを向いた人は「その人の左＝画面の右」、後ろ姿は「その人の左＝画面の左」
- 演技は**筋肉の動き＋原因 → 反応**で
- 否定形より肯定形（「後ろへ歩かない」→「いつも前へ歩く」）
- 静止画（場所・シート）と動画で言葉を分ける：Li-MATTE（low contrast・lifted shadows）は静止画だけ。動画は明暗の差を大きく、夜は大半を暗く
- 画像では粒子の言葉（film grain）を外す。粒子は仕上げで
- 「試す」のコードを使うときは、同じ参照・同じ本文で1か所だけ違う2本を比べる案を見積もりと一緒に出す
- 生成のあと、効いた／効かなかったをコードごとに1行記録し、この辞書の「AI の注意」に書き足していく

# 05 制作ボードと動画プロンプト

台本（01）・シート（02）・場所（03）・カメラのコード（04）がそろったら、**制作ボード**にまとめ、生成前の点検を通してから動画プロンプトを書きます。
画像ができてすぐ見積もり・生成に進まないこと。ここを丁寧にやるほど、生成のやり直しが減ります。

---

## 1. 制作ボード（白い背景の HTML のページ1枚）

### 1-1. いちばん上：場面の並び（1行＝生成1回）
| 列 | 中身 |
|---|---|
| 札 | G1・G2…（生成の単位） |
| 長さ | 秒 |
| 中身 | 1行で |
| 作り方 | モデル名・解像度（例：Seedance 2.5・480p で試す） |
| チェック | ☐ 参照の準備 ☐ プロンプト ☐ 点検表 ☐ 試しの生成 ☐ 確認 ☐ 本番の解像度 |
| 想定クレジット | 下の**値段の欄**に書き込んだ数字だけで計算し、どの解像度の値段かを書く。欄が空なら「画面で確認」 |
- 表の下に**合計**と「やり直しを見込むなら ×1.5」

**値段の欄（ツールの画面で確認して、ここに書き込む）**
| ツール・モデル | 解像度 | 長さ | 値段（クレジット） | 確かめた日 |
|---|---|---|---|---|
| （例：Seedance 2.5） | （例：480p） | （例：1秒あたり／1回あたり） | 画面で確認して記入 | |
| | | | | |
- 数字はこのキットに書いていません。**値段はツールや日によって変わる**ので、生成の前に毎回ツールの画面で確かめ、この欄を直してから見積もる
- 欄が空のまま、記録のない数字で見積もらない

### 1-2. 本（G）ごとのページ（タブで切り替え）
上から順に：
1. **ねらい1行**と、前の版からの直し方
2. 生成した動画（モデルごとに左右に並べる。まだなら「まだ生成していません」の枠）
3. 0.5秒ごとのコマの連写（時刻つき）
4. 出る人・物・場所の画像（シート・小物・場所。無いものは「画像なし」と出す）＋**画面で付ける名前（@名）を大きく＋「名前をコピー」**
5. **配置図**（上から見た図）＋カメラ表
6. 大きさの比較表・感情設計の表
7. **コンマ秒の表**
8. 英語のプロンプト全文＋「コピー」ボタン（文字数も）
9. 生成前の点検表の結果
- 文字だけのページにしない。画像・図・表を並べる
- 作り直しの案は、その本のページの中に入れる（別の場所に置かない）
- 参照画像は**ファイル名＝@名**にしておく

### 1-3. ボードの HTML の最小の見本
白い背景・本ごとのタブ・プロンプトごとのコピーボタンだけの形です。ここに画像・表を足していきます。
```html
<!doctype html>
<html lang="ja"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>制作ボード</title>
<style>
 body{background:#fff;color:#222;font-family:sans-serif;margin:16px}
 .tabs button{padding:6px 14px;border:1px solid #ccc;background:#f4f4f4;border-radius:6px 6px 0 0}
 .tabs button.on{background:#fff;font-weight:bold}
 .page{display:none;border:1px solid #ccc;padding:12px}
 .page.on{display:block}
 pre{white-space:pre-wrap;background:#f7f7f7;padding:10px}
</style></head><body>
<div class="tabs">
 <button class="on" onclick="show('g1',this)">G1</button>
 <button onclick="show('g2',this)">G2</button>
</div>
<div class="page on" id="g1">
 <h2>G1 ねらい：（1行）</h2>
 <img src="loc_bakery_night.png" width="320" alt="場所の画像">
 <pre id="p-g1">SCENE CONTEXT: ...</pre>
 <button onclick="copy('p-g1',this)">コピー</button>
</div>
<div class="page" id="g2"><h2>G2 ねらい：（1行）</h2><p>まだ生成していません</p></div>
<script>
function show(id,b){document.querySelectorAll('.page,.tabs button').forEach(e=>e.classList.remove('on'));document.getElementById(id).classList.add('on');b.classList.add('on')}
function copy(id,b){navigator.clipboard.writeText(document.getElementById(id).textContent).then(()=>{b.textContent='コピーしました'})}
</script>
</body></html>
```
- プロンプトが増えたら、`<pre id="p-…">` と「コピー」のボタンを1組ずつ足す（id をそろえる）

---

## 2. 立体で考える：配置図・方角・カメラの位置

### 2-1. 配置図（上から見た図1枚）
- 配置図は**手書きの写真でも、表と言葉でもよい**（きれいな図でなくてよい。下に書くものが分かれば足りる）
- **固定物を方角つきで**（扉・段・窓・机・棚）。大きさ（m）の目安も
- **人物**：始まりの位置（薄い丸）・終わりの位置（濃い丸）・顔の向き（矢印）・動き（点線）
- **カメラ**：番号つきの三角と、写る範囲の扇
- **イマジナリーライン**（2人を結ぶ線）を1本。カメラはいつも線の片側
- 横に**カメラ表**：カット・高さ・レンズ・どこからどう撮るか
- ショットごとの**写る物の表**：画面の左・中央・右・手前・奥に誰と何が写るか

### 2-2. 方角と画面の左右
- 場所ごとに東西南北を決める（例：窓＝東の壁、扉＝南）
- 「北を向いて撮ると窓＝画面の右」のように、**カメラの向きと画面の左右の対応**を書く
- プロンプトでは、方角は「部屋の地図」の段落だけで使い、**ショットの文では必ず画面の左右・手前／奥で言い直す**（方角だけだと AI はほぼ守らない）

### 2-3. 幾何で撮れないものを見抜く
- 「画面（スマホ・手紙）」と「それを見ている人の正面の顔」は1カットで同時に撮れない → 肩ごしに画面 → 切り返しで顔、の2カットに割る。**向きが反対なので、2本は別の生成**にする（顔の側の場所の画像を別に作る）
- **1回の生成の場所の画像は1枚・カメラはその画像と同じ向き**。1回に2ショット入れてよいのは、同じ向きのとき（寄る・引く・横にずれる）だけ。切り返しは、反対側の場所の画像を別に作り、別の生成にする（03 の2節）
- 並んで座る2人の肩ごしは撮れない（手前の人が反対側に出る）
- 「右肩越し」と書いても、肩が画面のどちらに入るかは向きで変わる。**肩が画面のどちらに入るか**で決める
- カメラが壁を突き抜けていないか、引きの終わりが部屋の広さに収まるか

### 2-4. Blender のプリビズと「配置図＋方角＋原因 → 結果」の使い分け
| 場面 | やり方 |
|---|---|
| 人が少ない・場所が1つ・動きが単純 | **配置図＋方角の表＋カメラの段＋原因 → 結果**の段で足りる。プリビズなしで生成してよい |
| 人が多い・込み入る（群衆・追いかけ・乗り物・カメラが大きく動く） | **Blender のプリビズ**（箱の人形で位置と動きを確かめる） |
| 配置図だけで生成して崩れた | そのショットだけプリビズを作る |

**Blender プリビズの作り方（Claude が Python のスクリプトを書く）**
- 床・壁・扉＝箱、人＝高さ1.7m の円柱＋頭の球。名前は @名に合わせる
- 24fps・画角は作品と同じ。カメラの経路にキーフレーム（止まる所は同じ値で保つ）
- ショットの境目にマーカー。Workbench で書き出して mp4
- **レンズの換算をそろえる**（センサー幅36mm）：縦に写る高さ（m）＝距離（m）× 36 ÷ 焦点距離（mm）
- 書き出しは版の名前で残す（上書きしない）
- プリビズから持ち帰る数値：区間の秒・移動距離・速さ・歩数・焦点距離・人と人の距離・画面の左右 → プロンプトに書く
- プリビズの画像・動画を参照に入れるときは「the grey blockout is for positions only, not for texture, colour or light」と書く

---

## 3. 大きさの比較表（ラインナップ）

- 人物（帽子・耳は別に）と、扉・家具・小物を横一列に並べる（プリビズの箱で撮るか、表だけでも）
- 表の列：名前・高さ・「誰の肩／頭と同じか」
- **プロンプトでは cm に頼らない**。同じ画面の人と物を**比べる言葉**で
  - the counter reaches her hip／the door is twice her height／the cake is the size of her palm
  - 大きな物は「人の背の何倍か」（stands as tall as four people stacked head to toe）
- 小さな小物は文だけだと普通の大きさに戻る → 小物を持った**始めの画**を1枚作って参照に入れる
- 低い画角・広角では大きさが狂いやすい：物を人より奥に、少し離れて、見上げは浅く
- 全員と主な物が正しい大きさで入った**マスターの引きの絵**を1枚作り、全ショットの参照に（群衆・広い場所ではとくに。先にこの1枚だけ OK をもらう）

---

## 4. 感情設計の表（画面に出る全員）

| 人物 | 原因（何を見た／聞いた） | 気持ち | 姿勢 | 手 | 目線 | 声と音 |
|---|---|---|---|---|---|---|
| 彼女 | 店の奥の彼と目が合う | 驚き → 照れ | 背すじが伸び、半歩止まる | 濡れた髪を耳にかける | 彼 → 床 → また彼 | 小さな息 |
| 彼 | ドアベルの音 | 興味 | 前かがみのまま止まる | 拭いていたカップを置く | 扉の彼女へ | — |

- **「見る」演技には、見ている物のショットを必ず組む**（顔 → 目線の先の物（肩ごし／主観）→ 反応）。見られている物の位置を配置図に書く
- **「waiting」「standing」「looks」だけの人を作らない**。全員に姿勢・手・目線
- こらえる場面は涙の言葉を使わない（床を見たまま・まばたきが速い・あごに力・のどが1回動く）
- 主役だけで済ませない。背景の人も

---

## 5. コンマ秒の表（ボードの決まり）

- 要約の文ではなく、**0.1〜0.5秒ごとの行**
- 列は **番号｜秒｜主語｜述語｜どこで｜どこへ｜カメラ（ショット・レンズ・動き）｜音**（01 の 7-2 と同じ形）

| 番号 | 秒 | 主語 | 述語 | どこで | どこへ | カメラ（ショット・レンズ・動き） | 音 |
|---|---|---|---|---|---|---|---|
| 1（カット1） | 0.0–0.4 | 女性の右手 | 取っ手をつかむ | 入口の外 | 画面の右の店内へ | 膝から上・標準・固定 | 雨音 |

- 主語には人だけでなく物と力も（扉が・カップが・風が）。「どこへ」には動く向きと**視線の先**を画面の左右で
- カメラのマスには「ショット（大きさ・アングル・位置）・レンズ（焦点距離・ピント）・動き」を3つ並べる。スローもこのマスに（例：固定・4分の1の速さのスロー）
- 「カット」の列は置かない。カットが変わる行だけ、番号に「（カット2）」の印と上に太い線
- 1ショットの長さに決まった秒数はない。**見本の動画のテンポを測って決める**。目安は1.2〜4秒。長すぎると AI が勝手にカットを入れる
- 体（誰の・どこが・どう動く）・物（何が・どう変わる）・カメラの3つを書く。「割れる」「驚く」の1語で終わらせない
- 力の場面は**触れる瞬間の行**を立てる（01 の 7-4）。力をかける人の視線と体は相手を向く（01 の 7-5）
- 表は画面の幅に収め、すべてのマスで文字を折り返す
- **英語のプロンプトは、この表から書く**

---

## 6. 動画の AI が分かっていないこと（毎回書く）

| 分かっていないこと | 書くこと |
|---|---|
| 人は通路を歩くもの | 足もとの面（石の道・床）と、近づかない物（花壇・芝生・ベンチ） |
| 方角 | 配置図の言葉で、画面の左右と手前／奥 |
| 脇の人の言語 | 「all background voices and murmurs in English」など、ざわめきの言語も |
| 状態の変化 | 状態が変わったらその状態のシートを渡す（文より画像が勝つ） |
| 動作の動機 | 誰に向けて・何を見て・なぜするか |
| 物理 | 触れた瞬間・向き・距離・何に当たるか |
| 1ショットで変えられる大きさ | 約3倍まで。超えるならカットを分ける |
| 2カット目の頭 | 人が入るまで1秒前後遅れることがある → 編集で詰める余白をとる |
| キャラシートの正面の立ち姿 | 「シートは顔・髪・服だけ。体の向きはこの場面のとおり」 |

---

## 7. Seedance 2.5 のプロンプト（例として。ほかの動画 AI でも同じ考え方）

### 7-1. 段の順番
```
SCENE CONTEXT        全体の要約・写実の方針（長さ・縦横の比の決まりは FORMAT に）
ACTIVE REFERENCES    参照ごとに「何を取るか」を1つだけ（重ねない）
ROOM LAYOUT          部屋の地図（方角はここだけ）と各人の持ち場
LOOK                 04 の K- を場面の言葉で（静止画用の言葉を入れない）
LIGHT                実際の光源・明るい側・影の向き（画面の位置で）
FORMAT               長さ・ショットの数・HARD CUT の秒・縦横の比（縦なら場所の画像の切り出し方も）
SHOT 1 / SHOT 2      秒ごと：カメラ（ショット・レンズ・カメラワーク）／Frame-left・Centre・Frame-right・Foreground・Background／動き／演技
STORY OF THIS SHOT   原因 → 結果（何が起きて、だからどうなるか）
PERFORMANCE          筋肉の動き＋原因 → 反応
PHYSICS              重さ・接地・触れる瞬間・布や髪
SCREEN DIRECTION     誰が画面のどちらか・進む向き・目線の向き（独立した段で）
AUDIO                セリフ（誰が・どの言語・声の特徴を毎回同じ英語で）・効果音・環境音
POSITIVE LOCKS       変えてはいけないものを肯定形で列挙（顔・服・人数・持ち物・左右）
```
- **見出しの段は独立させる**（ショットの文の中に混ぜると負ける）
- 部屋の地図・LOOK・LIGHT の3つは、同じ場面の全ショットで**一字一句同じ**に

### 7-2. 書き方の決まり
1. **肯定形**で書く：「後ろへ歩かない」→「いつも前へ歩く」。否定を書くなら、どのショットに効くかも（In shot 1 only, …）
2. **左右はカメラから見た画面の左右**（frame-left／frame-right）
3. 各ショットの文で、毎回 @名を出す（「彼女が」ではなく「@cha_anna_v1 が」）
4. 固定物を毎ショット1つ以上名指しして、位置の錨にする。動きの場所は「2つの固定物の間」で（between the door and the counter）
5. 大きさは「何が見えるか」「何と比べてどれくらいか」で（％・cm は表の側だけ）
6. **FOV の度数**でレンズを書いてもよい（a 47° field of view）。mm より効くことがある（04 の L-DEG・試す）
7. カメラの動きは「画面に見える結果」で（背景が画面の右から左へ流れる・下の縁から床が入ってくる）。数値は1ショットに2つまで
8. 演技はラベル語（sad）でなく筋肉と息で
9. 夜は部屋の大半を暗く。「low contrast・lifted shadows・faces always clearly lit」を動画に書かない
10. 涙・wet・tears など、出したくない表情を呼ぶ言葉を書かない
11. 合成感を消す段：同じ光・接地の影・足あと・服が風や雨に反応・スタジオの光なし
12. 長さの目安：英語で約8,000字以内。削るときも、決めたこと（暗さ・方角・因果・感情）は消さない
13. 1回の生成の参照は6枚くらいまで（ツールの上限も確かめる）
14. **1回の生成の場所の画像は1枚。カメラはその画像と同じ向き**。2ショット入れるのは同じ向き（寄る・引く・横にずれる）のときだけ。切り返しは別の生成に
15. 1ショットの長さは見本のテンポで決める（目安1.2〜4秒）。長すぎると AI が勝手にカットを入れる
16. 16:9 の場所の画像を 9:16 の縦の動画で使うときは、FORMAT の段に「Vertical 9:16 framing; use the location image as the environment reference, keep its layout and lighting, crop to the central area around the characters.」（03 の5節）

### 7-3. 代表のプロンプト1本（汎用の場面：雨の夜のパン屋・2ショット・7秒・セリフなし）
- 2ショットとも、**場所の画像と同じ向き**（東の壁から西を見る）。2ショット目は同じ向きのまま寄って、少し横にずれるだけ
- 肩ごしの切り返し（反対側から撮る）は入れない。入れるなら、反対側の場所の画像を作って別の生成にする
- 段の順は 7-1 と同じ（FORMAT は LIGHT のあと）

```
SCENE CONTEXT: a 7-second live-action scene, two shots with one hard cut, both seen from the same direction as the location image. Realistic, like a quiet independent film. A young woman, soaked by the rain, pushes open the door of a small bakery at closing time; the baker behind the counter looks up and sees her for the first time.

ACTIVE REFERENCES:
@cha_anna_v1: the woman. Take only her face, hair, makeup and costume; ignore the grey backdrop, the panel layout, the studio light and the front-facing pose. Her body direction follows this scene.
@cha_leo_v1: the baker. Take only his face, hair and costume in the same way.
@loc_bakery_night: the bakery, seen from the east wall looking west. Take the room, its materials and its colours. It is the only place in this video, and the camera in both shots looks the same way as this image.
These are the only two people in the video.

ROOM LAYOUT: the glass front door is in the south wall; the counter runs along the north wall; the window is in the west wall. Seen from the east wall looking west, the door is on frame-left, the counter is on frame-right, and the rain-streaked window is in the background between them.

LOOK: muted earth browns, olive greys and pale highlights; warm tones lean toward straw and old brass; the shop is dim but readable; only the deepest corners are rich black. Wide tonal range; the rain outside is cool blue-grey.

LIGHT: the only lights are one hanging lamp above the counter on frame-right and the cold street lamp outside the door on frame-left. The frame-right side of every face is lit warm; the frame-left side is lit cool and dim. Shadows on the floor fall toward frame-left.

FORMAT: 7 seconds, two shots, HARD CUT at exactly 3.5 s. Vertical 9:16 framing; use the location image as the environment reference, keep its layout and lighting, crop to the central area around the characters.

SHOT 1 (0.0–3.5 s): a full-body view from hip height by the east wall, a 47° field of view; the camera moves slowly back as she enters.
Frame-left: the glass door and @cha_anna_v1 behind it. Frame-right: the near end of the counter and @cha_leo_v1 behind it, small and soft, drying a cup. Background: the dark window streaked with rain. Foreground: the soft edge of the bread shelf, out of focus.
0.0–0.4 s: @cha_anna_v1's right hand grips the brass door handle.
0.4–0.6 s: she leans her shoulder into the door and pushes.
0.6 s: the door swings inward and the bell above it rings.
0.6–2.0 s: she takes one step onto the doormat; water drips from her hair onto the mat; she turns her face toward frame-right, toward the counter.
2.0–3.5 s: she stops, catches her breath, and tucks a wet strand of hair behind her ear; her eyes search the shop toward frame-right.

HARD CUT at 3.5 s.

SHOT 2 (3.5–7.0 s): the same direction as shot 1; the camera is closer and a little to frame-right, at shoulder height, a 29° field of view, perfectly still.
Frame-left of centre: @cha_anna_v1 from the chest up, sharp, the door behind her. Frame-right: @cha_leo_v1 behind the counter from the waist up, softer, the counter reaching his hip.
3.5–4.5 s: @cha_leo_v1 lifts his head from the cup he is drying and sets the cup down on the counter.
4.5–5.8 s: @cha_anna_v1 meets his eyes; her back straightens and she stops after half a step toward the counter.
5.8–7.0 s: her gaze drops to the floor, then comes back up to him; one corner of her mouth lifts a little.

STORY OF THIS SHOT: she runs in only to get out of the rain; because the bell rings, he looks up; because he is looking at her, she becomes aware of how wet she is.

PERFORMANCE: @cha_anna_v1 breathes fast through her mouth for the first two seconds, then slower. @cha_leo_v1 keeps still, his hands resting on the counter, his eyes on her.

PHYSICS: the door is heavy and swings slowly; her coat is dark and heavy with water and sticks to her arms; each drop lands on the mat and darkens it; a soft contact shadow lies under her shoes.

SCREEN DIRECTION: in both shots @cha_anna_v1 is on frame-left, on the door side, and @cha_leo_v1 is on frame-right, on the counter side. She looks toward frame-right at him; he looks toward frame-left at her. The camera looks west in both shots and stays on the same side of the line between them.

AUDIO: heavy rain outside, muffled when the door closes behind her; one bright ring of the door bell at 0.6 s; the soft clink of the cup at 4.2 s. No dialogue. No music.

POSITIVE LOCKS: exactly two people; the same faces and costumes as the references in every shot; the door always on frame-left and the counter on frame-right; the camera looks the same way as the location image in both shots; the counter reaches his hip; the bakery stays dim, lit only by the counter lamp and the street lamp.
```

### 7-4. セリフありの見本（7-3 の続き・2ショット・6秒）
- 01 の4節で決めた**声**を、ここで英語の1文にして使う。**同じ人の声は、どの生成でも一字一句同じ英語**で書く
- 日本語のセリフは、**引用符の中に原文のまま**書く（英語に訳さない）
- **1ショットにセリフは1つ**。話す人だけ口が動き、ほかの人は口を閉じている、と毎ショット書く
- 段の順は 7-1 と同じ。ROOM LAYOUT・LOOK・LIGHT は 7-3 と一字一句同じ

```
SCENE CONTEXT: a 6-second live-action scene that continues the bakery scene, two shots with one hard cut, both seen from the same direction as the location image. Japanese dialogue, one line in each shot.

ACTIVE REFERENCES:
@cha_anna_v1: the woman. Take only her face, hair, makeup and costume; ignore the grey backdrop, the panel layout, the studio light and the front-facing pose. Her body direction follows this scene.
@cha_leo_v1: the baker. Take only his face, hair and costume in the same way.
@loc_bakery_night: the bakery, seen from the east wall looking west. Take the room, its materials and its colours. It is the only place in this video, and the camera in both shots looks the same way as this image.
These are the only two people in the video.

ROOM LAYOUT: [7-3 と一字一句同じ]

LOOK: [7-3 と一字一句同じ]

LIGHT: [7-3 と一字一句同じ]

FORMAT: 6 seconds, two shots, HARD CUT at exactly 3.0 s. Vertical 9:16 framing; use the location image as the environment reference, keep its layout and lighting, crop to the central area around the characters.

SHOT 1 (0.0–3.0 s): a medium close-up of @cha_leo_v1 from the chest up on frame-right, behind the counter, at his eye level, a 29° field of view, perfectly still. Frame-left: the edge of the door frame, soft.
0.0–0.5 s: @cha_leo_v1 puts the cloth down on the counter and looks toward frame-left at her.
0.5–2.5 s: @cha_leo_v1 says in Japanese: "もう閉店ですよ". Only @cha_leo_v1's mouth moves.
2.5–3.0 s: he waits with his lips closed, his eyes on her.

HARD CUT at 3.0 s.

SHOT 2 (3.0–6.0 s): the same direction as shot 1; the camera has moved sideways toward frame-left: a medium close-up of @cha_anna_v1 from the chest up, frame-left of centre, the glass door behind her; @cha_leo_v1 is a soft shape at the frame-right edge.
3.0–3.5 s: @cha_anna_v1 lowers her eyes to the floor, then lifts them to him.
3.5–5.5 s: @cha_anna_v1 says in Japanese: "……少しだけ、雨宿りさせてください". Only @cha_anna_v1's mouth moves; @cha_leo_v1 keeps his lips closed.
5.5–6.0 s: she holds his gaze with her lips closed; her shoulders rise with one breath.

STORY OF THIS SHOT: because he tells her the shop is closed, she has to ask to stay; because she asks so quietly, he does not answer yet.

PERFORMANCE: @cha_leo_v1 speaks without moving his hands, his eyes steady on her. @cha_anna_v1 holds the strap of her bag with both hands; her breath is still a little fast from running.

PHYSICS: water still drips from the ends of her hair onto her coat; the cloth lies where he put it down.

SCREEN DIRECTION: @cha_leo_v1 is on frame-right and looks toward frame-left; @cha_anna_v1 is on frame-left and looks toward frame-right. The camera looks west in both shots.

AUDIO: Japanese dialogue only, exactly the two lines above, each spoken once, word for word. @cha_leo_v1's voice: a low, slow, slightly husky male voice, calm and quiet. @cha_anna_v1's voice: a slightly high, quick female voice that grows softer at the end of each sentence, a little out of breath. Heavy rain outside, muffled. No music.

POSITIVE LOCKS: exactly two people; one line of dialogue per shot; in each shot only the speaker's mouth moves and the other person's lips stay closed; the same faces, costumes and voices as before; he is always on frame-right and she on frame-left; a clean picture with no captions or on-screen text.
```
- 字幕は編集で載せる（06 の5節）

---


## 8. 生成前の点検表（全部「はい」になるまで生成しない）

### 8-0. 点検表の前に：「画」で OK をもらう
文字の表の OK は「流れ」の OK で、「画」の OK ではありません。作る人が画を初めて見るのが生成のあとだと、そこで直しが一気に出ます。生成の前に次の5つをします。

1. **カットごとの「見たい画」を、4コマずつ画で見せて OK をもらってから動画にする**。安い画像生成か、前に作った動画のコマで作る。確認用だけで、動画のスタートフレームにはしない（16:9 に 4:3 のコマ4つ）
2. **作る人の決まりの一覧を1枚にまとめ、プロンプト1本ずつ照らした結果を見せてから生成する**。これまでに言われた直し（正面にしない・反応は控えめ・会話に間 など）を、毎回一から言わせない
3. **1本＝出来事1〜2個**。セリフの前後の間を秒で書く。詰めると演技がせかせかする
4. **仮の答えで進めない**。決まっていない所は、生成の前にまとめて聞く
5. **いちばん難しい1本を先に試して**方向を確かめてから、残りを作る


| # | 見るところ | はい／いいえ |
|---|---|---|
| 1 | 出てよい人は**参照画像のある人だけ**か。カットごとに映る人／映らない人を書いたか | |
| 2 | **セリフは話す人の寄り**か。「画面の中の◯◯が話し、口が動く。ほかの人の口は閉じている」。1ショット1セリフ・日本語は原文のまま引用符で・声の特徴は毎回同じ英語か（7-4） | |
| 3 | **夜は部屋の大半が暗い**か。光源の位置・明るい側・影の向きをショットごとに画面の位置で書いたか | |
| 4 | **場所の画像と部屋の説明が一致**しているか（広さ・窓・壁の色・家具を言葉でも） | |
| 5 | 人物の**姿・状態**（人間／動物・濡れた・汚れた）が台本と合い、その状態のシートがあるか | |
| 6 | **出したくない表情を呼ぶ言葉**がないか（涙・wet・tears） | |
| 7 | **持ち物・人数**が台本とつながり表に合っているか | |
| 8 | **配置図とショットの左右が一致**しているか。固定物を毎ショット1つ以上名指ししたか。イマジナリーラインを越えていないか | |
| 9 | **人と物の大きさ**を比べる言葉で書いたか（cm だけにしていない） | |
| 10 | **視線の先が見えるか**（「見る」に見ている物のショットがある） | |
| 11 | **画面の全員に姿勢・手・目線**があるか | |
| 12 | **原因と結果**が分かるか（力が目に見える場面は同じ画面に、見えない場面は3拍） | |
| 13 | **誰がやったかが顔で分かる**か（腕だけにしない） | |
| 14 | **力の場面に触れた瞬間の行**があり、力をかける人の顔と体が相手を向いているか | |
| 15 | **1ショットに出来事は1つ**。1回の生成は2ショットまで。秒で「何がどこでどうなる」がある | |
| 16 | **どのショットにもカメラの定石のコード**と、カメラの動き（または固定の理由）があるか | |
| 17 | **世界観の明るさ・色から外れるカット**がないか（夜の作品に昼の青空が1つ入っていない） | |
| 18 | 言われた直しが**残りの全ショット**に入っているか | |
| 19 | **解像度**は判定したい物に足りるか（細かいガラス・顔・手を見るなら 720p 以上） | |
| 20 | 昼と夜は別の生成に分けたか。参照は6枚くらいまでか | |
| 21 | **場所の画像は1枚**で、カメラはその画像と同じ向きか。切り返しは別の生成に分けたか。縦の動画なら FORMAT に切り出しの1文があるか | |
| 22 | 1ショットの長さは見本のテンポで決めたか（目安1.2〜4秒） | |
| 23 | 画面の中の写真・スマホの画面・手紙は、無地の明るい面にしたか（はめこみは 06） | |
| 24 | **まず1本だけ**試す計画か | |

- 点検表はボードの各本のページに貼り、あなたがボタンで「見積もりへ進む」を押す
- 別の Claude（サブエージェント）に、プロンプトを失敗の型に照らしてもらうと抜けが減る。当たりがゼロになるまで直す（最大4周くらい）

---

## 9. 生成のあと

1. 生成した動画を**0.5秒ごとのコマ**にして、配置図・コンマ秒の表と同じ秒で並べる
2. ずれた所も正直に書いて報告する（左右・大きさ・秒・表情・人数）
3. あなたが使うか直すかを決める
4. 直すときは、**良い版を残して悪い所だけ差し替える**。直すたびに全体を作り直すと、良い版から離れていく
5. 効いた／効かなかった書き方を、04 の辞書の「AI の注意」に1行足す

---

## 10. よくある失敗（短く）

| 失敗 | 直し方 |
|---|---|
| 1回の生成に、反対側から撮る肩ごしの切り返しを入れた | 場所の画像1枚・同じ向きのカメラ。切り返しは別の生成 |
| 1ショットが長すぎて、AI が勝手にカットを入れた | 見本のテンポで短く（目安1.2〜4秒） |
| 画像ができてすぐ生成した | ボード → 点検表 → 見積もりの順 |
| 1回に5本まとめて生成した | まず1本 |
| 6秒に出来事を8つ詰めた | 1ショット＝出来事1つ・2ショットまで |
| 「彼が見た物」が画面にない | 見ている物のショットを足す |
| 「待っている人」が棒立ち | 姿勢・手・目線 |
| 押していないのに相手が飛ぶ | 触れた瞬間の行・同じ画面に原因と結果 |
| カメラを見ながら相手を押す | 顔と体の向きを画面の左右で・シートは顔と服だけ |
| 方角だけ書いて左右が入れ替わる | 画面の左右で言い直す・カメラは線の片側 |
| 物が人と同じ大きさに見える | 比べる言葉・マスターの引きの絵 |
| 夜が明るく平ら | 静止画の言葉を動画に書かない |

# 03 ロケーション（場所の画像）

動画の AI は、**場所の画像の光と色を強く写します**。つまり作品の光と色（トンマナ）は、ロケーションシートでほぼ決まります。
文でどれだけ「夕方の柔らかい光」と書いても、場所の画像が昼の青空なら昼になります。

---

## 1. 画像を作る前に決める表（あとから変えると作り直し）

場所の画像を作ってから時刻・光・衣装・方角を変えると、画像を作り直すことになります。**最初に一度に決めます**（おすすめを先に書いて聞く）。

| 項目 | 決めること | 決めずに進めると |
|---|---|---|
| 画角 | 横（16:9・4:3）か縦（9:16）か | — |
| 時刻・天気 | 朝・昼・夕方・夜／晴れ・くもり・雨 | 場所の画像を全部作り直す |
| **光の向き** | 光源（太陽・窓・ランプ）がカメラから見て画面のどちらか。主役は**影の側から撮る**（逆光・横からの光）のがシネマティック。順光（光源がカメラの後ろ）にしない | 平らで素人っぽい画になる |
| ルック（色調） | 04 の K- から2案 → 1つに。参考のスチルがあれば、何を取るか（色・コントラスト・空の青さ）を言葉にする | 色が作品の途中でぶれる |
| 主役の衣装・顔の見え方 | 服・髪・帽子（顔が見えるか） | シートも作り直し |
| 出演者の全員 | 名前のある人・群衆・スタッフも見せるか | 後からグループのシートが要る |
| **場所ごとの方角とカメラの向き** | 窓・扉・海が画面のどちらに来るか（05 の配置図と同じ） | 人の向きを後から入れ替えることになる |
| 引きの距離と主役の大きさ | 引きで主役が「何と同じ大きさか」 | 遠すぎて見えない |
| 画面の文字・ロゴ | 場所の画像は無地で作り、文字は編集で載せる（のれん・看板など名物の文字も）。看板の名前は架空のものに | 崩れた文字が動画に残る |
| 1回の生成の参照の数 | 6枚くらいまで（ツールによって9枚が上限など） | 弾かれる・混ざる |

---

## 2. 場所の画像の決まり

| 決まり | なぜ |
|---|---|
| **人を入れない**（人物・キャラは描かない） | 人は動画でキャラシートから入れる。場所に人がいると、その人が動画に残る |
| **文字・ロゴなし**。のれん・看板・店の名前など、その場所の名物の文字も**無地**で作る | 文字は崩れる。文字は編集で載せる（06 の5節） |
| 横長 16:9 で作る（動画が縦でも） | 縦への切り出しは動画側で決める（下の「縦の動画で使うとき」） |
| **3/4 ビュー**（斜め45度くらいから） | 正面だけだと、カメラの向きを変えたとき AI が部屋の残りを想像で埋める |
| **芝居に必要な場所を全部入れる** | 扉・段・机・窓・倒れる場所など、台本で使う所が1枚に入っていると、ショットごとに位置がずれない |
| **カメラの向きどおりに作る** | 場所の画像の構図は、文より強く効く |
| **1回の生成に入れる場所の画像は1枚。カメラはその画像と同じ向き** | 2枚入れると、別のショットとして扱われてカットが増えることがある。画像と違う向きのカメラは、AI が部屋を想像で埋める |
| 1回の生成に2ショット入れてよいのは、**同じ向きのとき（寄る・引く・横にずれる）だけ** | 向きが同じなら、1枚の場所の画像で2ショットとも位置がそろう |
| **切り返し（反対側から撮る）は、反対側の場所の画像を別に作り、別の生成にする** | 反対側の画像がないと AI が想像で埋める。2本は編集でつなぐ |
| 同じ家・同じ建物の続きは、先にできた1枚を「同じ場所の見本」として**1枚目**に添付 | 壁の色・床・窓・飾りがそろう |
| 使わないセットが描いてあれば、使う所だけ切り抜いた版を作る | 余計な物が動画に出る |
| 見上げ・目の高さのショットに天井画を入れない | 空の代わりに天井が出る |

---

## 3. ギラつかせない書き方（GPT の画像でとくに大事）

AI の画像は、放っておくと**ギラギラ・つやつや・彩度が高い**画になりがちです。そのまま動画にすると、スチール感・プラスチック感になります。

### 3-1. 原因と直し方
| 原因 | 直し方 |
|---|---|
| 光源が多い（シャンデリア・ろうそく数十本・ネオン） | **光源を1つ**にする（窓からの低い日など）。ほかの照明は消えていて形だけ見える |
| 部屋じゅうが同じ明るさ | 光の届かない所は暗がりに沈める |
| 床も金もガラスもつやつや | つやを消す：大理石 → 古い木の床、金 → くすんだ古い金、クリスタル → 普通の薄いガラス |
| 物が多すぎる | 物を減らす。使った跡を少し |
| 彩度が高い | 色の言葉を素材の色で書く（壁はレンガ色・カーテンはオリーブの緑） |

### 3-2. 使わない言葉
`golden` `glowing` `cinematic` `neon` `crystal` `polished` `glittering` `mirror ball` `silhouette` `fine film grain` `grainy`
- 否定形（no shine・no rim light）は、かえってその物を呼び込むことがある。**あるものだけを肯定形で**書く
- 粒子（グレイン）は画像に入れず、仕上げ（06）で足す

### 3-3. ギラつかせない共通の文（各プロンプトの最後に・色は作品に合わせて変える）
```
Small pools of pale honey light; the shadows are soft dark green with visible detail; the highlights are soft ivory. Every surface is matte: dull aged brass and copper, worn velvet, old painted wood, weathered stone, lamps with frosted shades. Clean, smooth image without grain. Calm and quiet, like a still from a gentle period film.
```
- 影の色は作品の色で（緑の家なら soft dark green、石の町なら soft cool grey-brown など）
- 「low contrast・lifted shadows」は**静止画の場所の画像だけ**の言葉。**動画のプロンプトに書くと夜が明るく平らになる**（05）
- 暗い場面では「soft, gentle, low contrast」を書くと、AI が画全体を明るく持ち上げることがある → 暗さを点検

### 3-4. できた画像を少し弱める（仕上げ）
GPT の画像は少しのざらつきとギラつきが残りやすいので、手元で軽く弱めた版を使います（元の画像は残す）。
- 手順の例（OpenCV や画像ソフトで）：ざらつき取り（弱め）→ 彩度 ×0.88 → コントラスト ×0.90 → いちばん暗い所を少し持ち上げる（約2.5%）
- ffmpeg なら：`ffmpeg -i in.png -vf "hqdn3d=2:2:3:3,eq=saturation=0.88:contrast=0.90:brightness=0.01" out.png`
- 左に元・右に弱めた版を並べた1枚を作って、あなたに見せる
- 色補正だけで直らないとき（光の粒・均一な明るさ・つや）は、**画像を作り直す**のが正解

---

## 4. GPT と Seedream の使い分け

| | GPT（ChatGPT の画像） | Seedream |
|---|---|---|
| 得意 | 言われた配置・物を正確に入れる。間取りどおり・細かい指定 | **自然でシネマティック**になりやすい。光と空気がやわらかい |
| 弱い所 | ギラつき・彩度・つやが出やすい。少しざらつく | 細かい配置の指定がずれることがある |
| 仕上げ | **弱めの仕上げ（3-4）が要る** | そのまま使えることが多い |
| 向く場面 | 芝居の場所が多い部屋・配置が大事な場所 | 雰囲気が主役の場所・外の景色・真後ろや真正面の追加 |

- 迷ったら、同じ依頼文で両方作って並べ、あなたに選んでもらう
- ほかに場所の画像向けの画像 AI があれば同じように試してよい。ホラー寄りの質感になるものもあるので、やわらかい恋愛・時代ものでは比べてから選ぶ

---

## 5. テンプレート（英語）

```
Photorealistic location plate, horizontal 16:9, rendered as a real photograph taken on a full-frame cinema camera on location. [場所を1文で：a small family-run bakery on a quiet side street, early evening]. No people anywhere in the image, no text, no logos.

VIEW: a three-quarter view from the [south-west] corner of the room looking toward the [north-east]; the [front door] is on frame-left, the [counter] runs along the back wall in the centre, the [window] is on frame-right. Everything the scene needs is in frame: [the door and its two steps, the counter, the bread shelves, the window seat, the open floor between the door and the counter].

SCALE: the counter reaches an adult's hip; the door is about twice an adult's height; the window seat is the height of a chair.

LIGHT: the only light is [the low evening sun through the window on frame-right]; the frame-right side of the room is lit, shadows fall toward frame-left; the far corners rest in soft darkness. The ceiling lamps are off.

MATERIALS: [old oak floor worn pale in front of the counter, painted wood shelves with chipped edges, a cotton curtain, a faded tiled wall]. A few signs of use: [a cloth folded on the counter, flour dust on one shelf].

COMPOSITION: foreground, lower third: [the edge of a wooden chair, soft]; middle ground: [the counter and the open floor]; background: [the back door and the shelves].

[ギラつかせない共通の文（3-3）]
```
- 方角（東西南北）と画面の左右を両方書く（05 の配置図とそろえる）
- 大きさは cm より「人の腰の高さ」「人の背の2倍」で
- 同じ場所の続き（切り返し用の反対側など）なら、冒頭に「Image 1 is the same bakery seen from the counter side; keep the same walls, floor, window and colours」

### 縦の動画（9:16）で 16:9 の場所の画像を使うとき
場所の画像は 16:9 のまま渡し、動画のプロンプトの FORMAT の段（05 の 7-1）に1文入れます。
```
Vertical 9:16 framing; use the location image as the environment reference, keep its layout and lighting, crop to the central area around the characters.
```
- 芝居に使う所（扉・机）は、場所の画像の中央寄りに置いておくと、縦に切っても画面に残る

---

## 6. 外から窓へ入る・場所が切り替わる場面

- 1本の生成で窓や扉を抜けさせない。**外の動画は窓の前で止め、中の動画はカーテンの内側から始める2本に分けて**、編集でつなぐ
- 場所が変わる・反対側から撮るときも同じ。**1回の生成の場所の画像は1枚**なので、場所ごと・向きごとに生成を分けて、編集でつなぐ

---

## 7. チェック表

- [ ] 画像を作る前の表（時刻・光の向き・ルック・方角・衣装・出演者）を決めた
- [ ] 人なし・文字なし・16:9
- [ ] 3/4 ビューで、芝居に必要な場所が全部入っている
- [ ] カメラの向きどおり。1回の生成の場所の画像は1枚で、カメラはその画像と同じ向き
- [ ] 切り返しがあるなら、反対側の場所の画像を別に作り、別の生成にした
- [ ] のれん・看板なども無地。文字は編集で載せる
- [ ] 光源は1つ（多くて3つ）。光源の位置・明るい側・影の向きを画面の位置で書いた
- [ ] 使わない言葉を書いていない／肯定形で書いた
- [ ] GPT の画像は弱めた版を作って並べて見せた
- [ ] 大きさを「人と比べる言葉」で書いた

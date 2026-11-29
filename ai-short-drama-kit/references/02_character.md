# 02 キャラクターシート

動画の AI（例：Seedance 2.5）に人物を覚えさせるための、**1枚の参照画像**を作ります。
画像のツールは例えば GPT（ChatGPT の画像）や Seedream。どちらでも同じ依頼文で作れるので、両方で作って並べて比べるのもおすすめです。

---

## 1. いちばん大事な形：16:9・灰色・3パネル

- **16:9・灰色の無地・3パネル・文字や枠なし**
  1. 全身の前：**顔は目・鼻・口のない、ぼかした肌色の楕円**（髪・まとめ髪は残す）
  2. 全身の後ろ（前と同じ大きさ・同じ立ち方を180度回した形）
  3. 顔の寄り（頭と肩。首の長さが分かるように胸の上で切る）
- 並び：左半分に全身2体（前・後ろ）、右半分に大きな顔の寄り。パネルの間に線・すき間なし。背景は1枚でつながっている
- **頭のてっぺんまで入れる**（頭が切れていると、頭の上に起きること＝帽子・ペンキ・雪などが乗らない）
- 衣装のシートも同じ3パネル。横向き・細部・小物・表情のパネルは**足さない**

**なぜ全身の前の顔を消すのか**：全身の顔は小さく、顔の寄りと少し違う顔になる。動画の AI はカットごとにどちらの顔を拾うか揺れて、別人に見えてくる。**顔の参照を1つだけにする**ため。

**背景は灰色**（白・黒にしない）。光は正面からのやわらかい光。色は作品のルックに合わせる。

---

## 2. 注意：Kling・Dreamina では「顔なしの全身」を使わない

| ツール | 顔なしの全身を入れると | 使う版 |
|---|---|---|
| Seedance 2.5（Higgsfield など） | 問題なし（この形がいちばん安定） | 顔なしの3パネル |
| **Kling**（reference-to-video など） | 全編**のっぺらぼう**になることがある | **全身にも顔を戻した版** |
| **Dreamina**（Trends Studio・AI Video） | 「ガイドライン違反」で止まることがある（日によって揺れる） | **全身にも顔を戻した版**、または**全身の頭を切り落として首から下だけ**にした版 |

顔を戻すときは、作り直さず**編集**で：
```
Edit the attached image. Change only one thing: on the left full-body front figure, replace the blank, blurred face oval with her real face. It must be the same face as the large portrait on the right. Keep everything else exactly the same: outfit, hair, body proportions, grey backdrop, three-panel layout and light.
```
首から下だけの版を使うときは、動画のプロンプトに「the full-body figures show that person's costume from the neck down; put the face from the portrait on top of that costume」と書きます。

---

## 3. 作る順番

| 順 | 作るもの | ポイント | 名前の例 |
|---|---|---|---|
| ① | **顔だけ**の写真（4〜6案から選ぶ・3:4） | 正面・肩から上・無地の灰色の背景・自然光・文字なし。作品の時代のカメラ・光・質感まで書く。顔が白く飛んだ案は選ばない（依頼文は 5-1） | cha_anna_face |
| ② | **服だけ**の写真（3:4） | 人なしの平置き、または首なしのマネキン。灰色の背景・全身の服と靴・文字なし。手に持つ物なし。途中で外す物（眼鏡・上着）も、最初に身につけているなら入れる（依頼文は 5-2） | cha_anna_outfit |
| ③ | **キャラクターシート**（16:9・3パネル） | ①②を合わせる（依頼文は 5-3） | cha_anna_v1 |
| ④ | **姿の違い**（髪を下ろす・眼鏡なし・別の衣装） | **作り直さず③を編集**。顔・服・体型・背景・並び・「前の顔なし」はそのまま（依頼文は 5-4） | cha_anna_night_v1 |
| ⑤ | 小物の寄り（指輪・ネックレス） | 細かい物は寄りを別に1枚。シートを作るときに一緒に添付（パネルにはしない） | cha_anna_ring |
| ⑥ | 集合写真（脇役・エキストラ） | 顔・ポーズの違う全員を1枚に | grp_staff_v1 |

- 選んだ画像には役目つきの名前を付け、ずっと同じ名前で呼ぶ。**ファイル名＝動画のツールで付ける名前**にしておくと取り違えない
- 名前の単語は絵を呼ぶことがある（green_witch → 緑の肌）。気になるときは中立の名前（cha_b03 など）に
- 動画に添付するのはシート・場所・集合写真。顔と服の写真はシートの材料
- **画面に顔が映る人は、端役もシートを作る**（店員・警備員など。セリフがなくても）

---

## 4. 途中で姿が変わる人は「その状態のシート」も作る

- ペンキをかぶった・濡れた・けがをした・変身したなど、**状態が変わったら、その状態のシートを編集で作る**（顔と服はそのまま）
- 作るのは、**何ショットも続けて見える変化（服が変わる・けが・ずぶぬれ）のときだけ**。前髪が少し湿る・袖をまくるなどの小さな変化は、シートを作らずプロンプトの言葉で書く
- 動画の本文に「髪から水がしたたる」と書いても、参照がきれいなシートだけだと、カットが変わるとシートの姿に戻る（**文より画像が勝つ**）
- 本文に「髪はシートのまま」のような文を書かない（状態の変化とぶつかる）

```
Edit Image 1: her hair and shoulders are now soaked from the rain, strands stuck to her cheeks, the coat darker where it is wet. Keep the face, outfit design, body proportions, grey backdrop and three-panel layout the same, with the face still erased on the full-body front view.
```

---

## 5. テンプレート（GPT・Seedream 用・英語）

- 順番は **5-1 顔 → 5-2 服 → 5-3 3パネルのシート → 5-4 姿の違いは編集**
- 画像の依頼文では **@ タグは使わず**、添付した順に Image 1／Image 2 と書く（@ を使うのは動画のツールだけ。8節）
- `[ ]` の空欄を残したまま渡さない

### 5-1. ① 顔の写真の依頼文
- 4〜6案作って、あなたが1枚選ぶ。選んだ1枚がこの人の顔の元になる
```
Photorealistic head-and-shoulders portrait photograph of one [age]-year-old [woman/man]. Front view: [she/he] faces the camera squarely with a direct gaze; the frame runs from just above the top of the head to just below the shoulders, so the whole head and hair are inside the frame. Vertical 3:4.

FACE: face shape [..]; eyes [..]; brows [..]; nose [..]; lips [..]; jaw and chin [..]; skin tone [..]; moles/freckles [..].

HAIR: [length, color, texture, how it is worn].

EXPRESSION: [口角・目・眉・頬で書く。6節の「休んでいる顔」と同じ].

CLOTHING: a plain [mid-grey] crew-neck top, so the face is the only subject. Ears and neck bare.

BACKGROUND: a plain seamless mid-grey backdrop, nothing else in frame.

LIGHT AND LOOK: soft natural daylight from the front, like a large window beside the camera; even light on both sides of the face. [作品の時代のカメラ・光・質感の言葉]. Natural skin texture with visible pores.

One person only. A clean picture with no text, no logos and no labels.
```

### 5-2. ② 服だけの写真の依頼文
- 人は写さない。人が写っていると、その人の顔や体型までシートに入ってくる
```
Photorealistic product photograph of one complete outfit with no person in the image: [the garments laid out flat on the floor in the shape of a body, seen from directly above / the garments on a headless dressmaker's mannequin, front view, with the shoes standing on the floor below it]. Vertical 3:4.

THE OUTFIT, all in frame from the collar to the shoes: [each garment: color + material + cut + details, one by one]; [shoes: color + material + shape]; [items worn at the start of the story, such as glasses or a jacket].

BACKGROUND: a plain seamless mid-grey backdrop and floor, a soft contact shadow, nothing else in frame.

LIGHT: soft, even daylight from the front so the true colours and fabrics show.

Only the clothes and shoes are in the image, shown in full and uncropped. A clean picture with no text, no logos and no labels.
```

### 5-3. ③ キャラクターシートの依頼文
- Image 1＝①の顔の写真、Image 2＝②の服の写真、の順に添付する
- **CHARACTER ANCHORS と HAIR は①の顔の写真を見て**、**OUTFIT は②の服の写真を見て**、1つずつ書く（写っていない特徴を足さない）
- 見本の顔と髪は「reproduce the face and hair from Image 1 exactly」と書く（新しい顔を作らせない）

```
Three-panel character sheet of one [woman/man] in a single 16:9 image: two full-body figures side by side in the left half and one large head-and-shoulders portrait filling the right half, all on one continuous seamless backdrop with no gutters, borders, frames, lines or text. Same person, same outfit, same backdrop, same light and same color grade in every panel; [she/he] is the only person in the image.

ACTIVE REFERENCES:
- Image 1: face and hair only — reproduce the facial structure, eyes, brows, nose, lips, skin tone, hair color and texture exactly. Ignore its clothing, background, lighting and crop.
- Image 2: clothing only — [garments], with the same colors, fabrics, fit and length, refitted to [her/his] body. Ignore the mannequin or the floor they lie on, the props and the background in that image.
- [Image 3: jewellery close-up only — ...]

CHARACTER ANCHORS (from Image 1): face shape [..]; eyes [..]; brows [..]; nose [..]; lips [..]; jaw and chin [..]; moles/freckles [..]; ears [..].

HAIR: [length, color, texture, how it is worn].

OUTFIT: [each garment: color + material + cut + details, one by one]. Hands empty.

BODY: [height, build, neck, head-to-body ratio]; the same build in all three panels.

PANELS:
- Panel 1 (left half, first figure): full body, front view, from above the top of the head to below the shoes with a little floor in frame. Face erased: a smooth, blank, softly blurred oval in a muted skin tone, with no eyes, nose or mouth; the hair stays visible around it, so the portrait is the only face reference in the sheet.
- Panel 2 (left half, second figure): full body, back view, same distance and scale as panel 1, the same stance turned 180°, the whole head in frame.
- Panel 3 (right half): large head-and-shoulders portrait cropped at the upper chest so the full length of the neck shows, face filling the center, direct gaze. Resting expression: [口角・目・眉・頬で書く。例：warm and alive, on the edge of a smile: the corners of the mouth lifted a little, the eyes bright and slightly narrowed, colour in the cheeks].

POSE: neutral standing pose, facing the camera squarely, weight even on both feet, arms relaxed at the sides, hands open and empty.

BACKGROUND: seamless neutral studio backdrop in a cool mid grey, floor blending into the wall, a soft contact shadow under the feet, nothing else in frame.

LIGHT AND LOOK: even, soft frontal key light with gentle falloff. [作品のルック：04 の K- から1つ、色の言葉で]. Low, gentle contrast, smooth clean image, natural skin texture.

CAMERA: full-body panels at eye level with a standard normal lens about 3 meters away; portrait panel with a short telephoto portrait lens at eye level.

POSITIVE CONSTRAINTS: identical face, hair, body proportions, garments and color across all three panels; the front full-body figure keeps the blank face oval; the top of the head is fully inside the frame in every panel; clean picture with no text or labels.
```

### 5-4. ④ 姿の違いの編集
```
Edit Image 1: [let her hair down so it falls below her shoulders / remove the glasses / change only ...]. Keep the face, outfit, body proportions, grey backdrop and three-panel layout the same, with the face still erased on the full-body front view.
```
- 眼鏡なし版は、眼鏡あり版を編集して外す（作り直すと顔がずれる）

---

## 6. 顔の寄りの表情＝「休んでいる顔」

- 顔の寄りの表情は、動画での**基準の顔**になる。指示が弱い瞬間、動画はこの顔に戻る
- その人物の物語の芯に合わせて、**口角・目・眉・頬**で書く（happy などのラベルで書かない）
  - 例（強気な人）：the mouth closed and level, one corner very slightly raised; steady eyes under calm, straight brows
  - 例（やさしい人）：the corners of the mouth lifted a little, the eyes soft and slightly narrowed, colour in the cheeks
- 表情の違いはシートに足さず、動画のプロンプトの演技の段（05）で書く

---

## 7. 参照写真の渡し方（よくある失敗）

| よくある失敗 | 起きること | 直し方 |
|---|---|---|
| 髪型の見本の写真に別の人の顔がある | AI がそちらの顔に寄せる | 見本の顔と服を**なめらかなぼかし**で隠し「髪型だけ」として渡す（モザイクより自然） |
| 服の見本に人が写っている | その人の別の服（制服など）まで着せる | 服だけのマネキン・平置きの写真で渡す。小物は小物だけを切り抜く |
| 写っていない特徴を文に足す | 別人になる | 写っているものだけを書く |
| ざらつく言葉（fine film grain・rough・frayed）を書く | 画がざらつく・汚れる | シートはなめらかに。粒子は仕上げ（06）で足す |
| 古い仮の顔も一緒に添付 | 顔が混ざる | 今回の参照だけを添付 |
| 衣装の写真の人の髪型を、キャラに合わせるか決めていない | 髪型が勝手に変わる | 先にあなたに聞く |
| 実在の人・作品の名前をプロンプトに入れる | 似せすぎ・弾かれる | 探すときだけ使い、プロンプトには入れない |

- ChatGPT などに続けて依頼するときは、毎回入力欄を空にしてから貼る（前の依頼文が残ってつながることがある）
- 1つの依頼で添付する画像は10枚くらいまでに

---

## 8. 動画のプロンプトでの呼び方（05 と共通）

**@ を使うか使わないか**
| どこで | 呼び方 |
|---|---|
| 画像の依頼文（GPT・Seedream など。顔・服・シート・場所） | **@ は使わない**。添付した順に Image 1／Image 2 |
| 動画のツールで、**参照の画像に名前を付ける欄があるとき** | **@名**（例：@cha_anna_v1）。付けた名前とプロンプトの名前を一字一句そろえる |
| 動画のツールで、名前を付ける欄がないとき | @ は使わない。添付した順に Image 1／Image 2 |

- 名前で呼ぶときは、各ショットの文でも毎回名前を出す（「彼女が」ではなく「@cha_anna_v1 が」）
- 「シートから取るのは**顔・髪・服だけ**。シートの灰色の背景・スタジオの光・並び・正面の立ち姿は場面に持ち込まない」と書く
  ```
  @cha_anna_v1: take only her face, hair, makeup and costume; ignore the grey backdrop, the panel layout, the studio light and the front-facing pose. Her body direction follows this scene.
  ```
- シートの持ち物（帽子・杖）が手に出ないように、場面で持たないなら「hands empty」と書く

---

## 9. チェック表

- [ ] 16:9・灰色・3パネル・文字なし／全身の前は顔なし（Kling・Dreamina 用は顔あり、または首から下）
- [ ] 頭のてっぺんまで入っている
- [ ] 顔 → 服 → シート → 姿の違いは編集、の順で作った
- [ ] 顔の写真は正面・肩から上・灰色・自然光／服の写真は人なし（平置きか首なしのマネキン）・服と靴が全部入っている
- [ ] CHARACTER ANCHORS・HAIR は顔の写真を、OUTFIT は服の写真を見て書いた
- [ ] 休んでいる顔を、口角・目・眉・頬で書いた
- [ ] 何ショットも続けて見える状態の変化には、その状態のシートがある（小さな変化は言葉で）
- [ ] 画面に顔が映る人は全員（端役も）シートがある
- [ ] ファイル名＝動画のツールで呼ぶ名前

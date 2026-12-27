# AI 短編ドラマ・キット（ai-short-drama-kit）

**[English guide → README.en.md](README.en.md)**

AI の画像・動画ツールで、**1〜3分の短編ドラマ**を作るためのスキルです。
あらすじの壁打ちから、キャラクターシート・場所の画像・カメラ・制作ボードと動画プロンプト・仕上げまで、6つの章で一緒に進めます。

| 章 | できること |
|---|---|
| 01 あらすじ | あらすじの壁打ち（型・採点・案を2〜3）、1話の組み立て、台本、コンマ秒の表 |
| 02 キャラクター | キャラクターシート（16:9・灰色・3パネル）の作り方とテンプレート |
| 03 場所 | 場所の画像（ロケーションシート）。光と色をここで決める |
| 04 カメラ | カメラ・光・演技・つなぎを、コードで選ぶ辞書 |
| 05 ボード | 制作ボード・配置図・感情設計・生成前の点検表・動画プロンプトの書き方 |
| 06 仕上げ | つなぎ・グレイン・アップスケール・書き出し・字幕 |

作り方の解説記事（Higgsfield ブログ）でも、このキットを使っています。

## 入れ方

**claude.ai（ブラウザ・アプリ）**
1. [ai-short-drama-kit.skill をダウンロード](https://github.com/shionabe/siioko/raw/master/ai-short-drama-kit.skill)
2. claude.ai の「設定 → Skills → 追加 → Skills をアップロード」で、保存したファイルを選ぶ

**Claude Code**
```
git clone https://github.com/shionabe/siioko.git
cp -r siioko/ai-short-drama-kit ~/.claude/skills/
```

## 使い方
Claude に「短編ドラマを作りたい」「あらすじを一緒に考えて」と話しかけるだけ。途中の章から始めてもかまいません。

---

# AI Short Drama Kit (English)

A Claude skill for making **1–3 minute short dramas** with AI image and video tools.
It walks you through six chapters: story brainstorming, character sheets, location images, camera, the production board and video prompts, and finishing.
The skill itself is written in Japanese, but you can talk to Claude in English.

**claude.ai:** [download ai-short-drama-kit.skill](https://github.com/shionabe/siioko/raw/master/ai-short-drama-kit.skill), then go to Settings → Skills → Add → Upload a skill.

**Claude Code:**
```
git clone https://github.com/shionabe/siioko.git
cp -r siioko/ai-short-drama-kit ~/.claude/skills/
```

License: MIT

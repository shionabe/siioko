# AI Short Drama Kit

A free Claude skill for making 1–3 minute short dramas with AI image and video tools.
You bring the idea and make the choices. Claude suggests stories, builds the tables, and writes the prompts.

> **Language:** the skill files are written in Japanese, but Claude can work with you in English. Just say so in your first message (see "Start here"). The image and video prompt templates are already in English.

## What it helps you with

| Chapter | What you get |
|---|---|
| 01 Story | Story ideas to compare, episode structure, a script, and a shot table timed to fractions of a second |
| 02 Characters | Prompts for character sheets that help keep the same face and outfit in every shot |
| 03 Locations | Location images that set the light and color of your drama |
| 04 Camera | A dictionary of shots, angles, camera moves, lighting, and acting that you pick by code |
| 05 Scene board | A top-view map, an emotion table, a checklist to run before you generate, and video prompts |
| 06 Finishing | Cutting, upscaling, film grain, subtitles, and export |

## What you need

- Claude, on claude.ai or in Claude Code
- An image tool, such as GPT Image or Seedream
- A video tool, such as Seedance 2.5 on Higgsfield

The skill is free. Any credits you use in the image and video tools are separate.

## Install

**claude.ai**
1. [Download ai-short-drama-kit.skill](https://github.com/shionabe/siioko/raw/master/ai-short-drama-kit.skill)
2. Go to Settings → Skills → Add → Upload a skill, and choose the file

**Claude Code**
```
git clone https://github.com/shionabe/siioko.git
mkdir -p ~/.claude/skills
cp -r siioko/ai-short-drama-kit ~/.claude/skills/
```

## Start here

Copy this into Claude:
```
Use the ai-short-drama-kit skill to help me make a short drama.
Please reply in English, and write all tables, boards, and scripts in English too.

My idea: [one or two sentences]
Length: [for example, 60 seconds]
Format: [vertical 9:16 or horizontal 16:9]

Start by giving me 2 or 3 story ideas to compare.
```

You can also start in the middle:
- "Make a character sheet prompt from these photos."
- "Suggest two camera options for each shot in this scene."
- "Check this video prompt before I generate."

## Tips

- **Start with the feeling.** Decide what you want viewers to feel, then build the story around it.
- **Open on the strongest moment.** Stop just before the answer so people want the next episode.
- **Don't generate straight from a summary.** Turn it into a timed shot table first.
- **Test one shot first.** Start with the hardest one, at a low resolution, before you make the rest.

## See how I use it

- Article with my full prompts: [How to make an AI K-drama](https://higgsfield.ai/@shion_movie_creator/blogs/ai-kdrama-short-drama-en)
- The drama I made: [Paint Me Pink on YouTube](https://www.youtube.com/@shion_movie_creator_ai)

## License

MIT. See [LICENSE](LICENSE).

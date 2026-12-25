# xian-tg-sticker

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

**Xian-Technology: 30 animated Telegram stickers starring Ronin**, Xian’s black viper in a vermilion scarf. Watch him reach for coffee, lose it laughing, or celebrate a successful build.

The second edition uses **24 drawings per reaction**. Follow the tears as they arc through the air in LOL, the flames as they turn to steam in Rage, and the little flash that follows a wink.

**[Add all 30 stickers on Telegram](https://t.me/addstickers/Xian_Technology)** · [Download the sticker pack](https://github.com/xian-technology/xian-tg-sticker/releases/latest/download/Xian-Technology.zip) · [Watch the full preview](Preview/Preview.mp4) · [See the still gallery](Preview/Contact-sheet.png)

![Ronin animates all 30 reactions, from a playful wink to the two Xian logo reveals.](Preview/Preview.gif)

## Find a reaction

Select a reaction to open its WebM file. The numbers follow the gallery from left to right, one row at a time. The [emoji guide](Emoji-guide.txt) pairs each file with its Telegram emoji.

| 01–10 | 11–20 | 21–30 |
| --- | --- | --- |
| [😉 01 Wink](Stickers/01-Wink.webm) | [🤔 11 Thinking](Stickers/11-Thinking.webm) | [❌ 21 Nope](Stickers/21-Nope.webm) |
| [☕ 02 GM](Stickers/02-GM.webm) | [😰 12 Panic](Stickers/12-Panic.webm) | [🫡 22 Respect](Stickers/22-Respect.webm) |
| [😴 03 GN](Stickers/03-GN.webm) | [😎 13 Deal With It](Stickers/13-Deal-With-It.webm) | [😊 23 Shy](Stickers/23-Shy.webm) |
| [😂 04 LOL](Stickers/04-LOL.webm) | [🔥 14 This Is Fine](Stickers/14-This-Is-Fine.webm) | [😘 24 Kiss](Stickers/24-Kiss.webm) |
| [😍 05 Love](Stickers/05-Love.webm) | [🚀 15 LFG](Stickers/15-LFG.webm) | [🤯 25 Mind Blown](Stickers/25-Mind-Blown.webm) |
| [😭 06 Sobbing](Stickers/06-Sobbing.webm) | [📈 16 Bullish](Stickers/16-Bullish.webm) | [🥳 26 Party](Stickers/26-Party.webm) |
| [😡 07 Rage](Stickers/07-Rage.webm) | [📉 17 Rekt](Stickers/17-Rekt.webm) | [⏳ 27 Waiting](Stickers/27-Waiting.webm) |
| [😱 08 Shocked](Stickers/08-Shocked.webm) | [💎 18 Diamond Hands](Stickers/18-Diamond-Hands.webm) | [💻 28 Builder](Stickers/28-Builder.webm) |
| [🤦 09 Facepalm](Stickers/09-Facepalm.webm) | [🍿 19 Popcorn](Stickers/19-Popcorn.webm) | [🔴 29 Xian Seal](Stickers/29-Xian-Seal.webm) |
| [🙄 10 Side Eye](Stickers/10-Side-Eye.webm) | [✅ 20 Yes](Stickers/20-Yes.webm) | [⚡ 30 Xian Monogram](Stickers/30-Xian-Monogram.webm) |

## Two Xian signatures

| 29 · Website seal | 30 · GitHub monogram |
| :---: | :---: |
| <img src="Source/xian-seal.svg" width="82" alt="White Xian mark on the vermilion seal"> | <img src="Source/xian-profile.jpg" width="82" alt="White Xian monogram on charcoal"> |
| Ronin bows beside the [website seal](https://github.com/xian-technology/xian-technology-web/blob/5400e96798cdd150223344d838da7397ddb579fd/assets/favicon.svg). | A lightning flash reveals the [GitHub profile mark](https://github.com/xian-technology). |

## Using the files

The [Stickers folder](Stickers/) contains the 30 individual uploads. Each file is a transparent, silent **512 × 512 VP9 WebM** at 24 fps. Most loops last two seconds. Good night lasts 2.5 seconds so the sleep bubble has time to grow and pop. The dark background appears only in the previews. The [first edition](https://github.com/xian-technology/xian-tg-sticker/releases/tag/v1.0.0) is still available.

To create a pack from these files, open Telegram’s [verified @Stickers bot](https://t.me/Stickers), choose the video sticker option, and follow the prompts. Send the WebMs as files in numerical order, pairing each one with an emoji. The bot asks for a display title and a unique short name for the share link. See [Telegram’s sticker guide](https://core.telegram.org/stickers#video-stickers) for the upload requirements.

## How Ronin moves

Each [source sheet](Source/Sheets/) contains 24 drawings in four columns and six rows. Read across each row from the top left. The animation holds some poses longer than others, giving Ronin time to wind up before a quick movement. The group preview fits Good Night into two seconds so the grid loops together.

**Wink, from the first blink to the last glint**

<img src="Source/Sheets/01-Wink.png" width="480" alt="Twenty-four drawings of Ronin blinking, flicking his tongue, winking and returning to a smile">

The [production notes](Source/Production.txt) include the ImageGen prompts, frame timings and finishing steps. The [validation report](Source/QA.csv) records the final file sizes, duration, frame counts and transparent margins. When changing a sticker, check the loop on both light and dark backgrounds and keep its filename consistent across the artwork and emoji guide.

## Key Directories

- `Stickers/` — the 30 stickers as WebM files
- `Source/` — drawings, logos, production notes and the validation report
- `Preview/` — animated and still previews

## Related Docs

- [AGENTS.md](AGENTS.md) — rules for changing stickers and publishing the pack
- [Emoji guide](Emoji-guide.txt) — the emoji of each sticker
- [Xian Technology](https://github.com/xian-technology) — all Xian projects

## License

MIT, see [LICENSE](LICENSE).

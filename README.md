# Cantonese Writer

Make flashcards that teach you how to write Cantonese.

Cantonese Writer is a free web page for people learning Cantonese. You give it the words you want to learn. It builds a deck for [Anki](https://apps.ankiweb.net/), the free flashcard app, and every card lets you practice writing the characters in Traditional Chinese, stroke by stroke.

A web browser is enough to make the deck. Install Anki when you are ready to study.

**Open the page:** https://joistad.github.io/cantonese-writer/

![Making a deck: the start page draws 寫粵字 stroke by stroke, then the deck gets a name, six words go in, the table fills with Jyutping and English meanings, and Generate Deck builds the file.](docs/demo.gif)

## What you get

A file whose name ends in `.apkg`. In Anki on a computer, choose **File → Import** and pick that file. On a phone, use Anki's import option and choose the same file.

Each word becomes one card:

- You write each character yourself, one stroke at a time, in the proper order. Anki checks every stroke as you draw it and shows a hint after a few misses. The buttons under the drawing area play the audio, show the stroke order, start the character over, and move on to the next character.
- When the word is finished, the card shows the character, its pronunciation in **Jyutping** (the standard way of spelling Cantonese sounds with Latin letters), and an English meaning.
- Cantonese has six tones, and each one has its own color: tone 1 red, 2 orange, 3 green, 4 blue, 5 purple, 6 grey. The characters and the Jyutping are colored by tone, so you see the tone pattern of a word at a glance.
- Spoken audio is optional. If you add it, the card says the word out loud in a Hong Kong Cantonese voice, not a Mandarin one.
- The menu on the card has settings you can change while you study: a grid behind the character, the light outline, tone-colored strokes, the size of the drawing area, and how many misses before a hint. Another menu opens the word in Pleco, Youdao, HanziCraft and other dictionaries.

## How to make a deck

1. Open the [live page](https://joistad.github.io/cantonese-writer/) and click **Create Deck**.
2. Type a name for the deck, or keep "Cantonese Writer". This is the name you will see in Anki.
3. Choose what the front of the card asks you (see below), then click **Next: Add Characters**.
4. Type your words in the box, with a space between them. `你好 飲茶 香港` becomes three cards. Press Enter or click **Add**.
   - Or choose **Paste a paragraph** and paste any Cantonese text. Every word is picked out, plus each character of the longer words on its own.
   - Or choose **Upload a file** and pick a `.txt`, `.csv` or `.tsv` file. Every Chinese word in it is added.
5. Look at the table. The Jyutping and the meaning fill in on their own. Tick rows and click **Remove Selected** to drop words you don't want.
6. Click **Generate Deck**. Your browser saves the file.
7. Import that file into Anki, then study it like any other deck.

The meanings come from CC-CEDICT, a free Chinese–English dictionary. If a word is missing from it, the page asks Google Translate, or puts together the meanings of the single characters. The Jyutping comes from the LSHK Jyutping table. When a character has more than one reading, the first one listed is used, so check words like 銀行 (the page gives hang4 for 行, not hong4) or 音樂. You can correct any field later in Anki's card browser.

The table has **Export CSV** too, if you want the word list as a spreadsheet.

## A few choices, all optional

**What the card asks you.** Under "Flashcard Layout", tick what the front of the card shows: the character, the Jyutping, the English meaning, or a mix. Many people tick only the English meaning, so the card asks them to write the word from its meaning. The back always shows everything. Leave "Include writing cards" ticked to get the writing practice. Click **+ Add type** if you want a second card per word that asks something else.

**Spoken audio.** Open "Cantonese Audio", tick "Include audio in generated cards", and paste a [Google Cloud speech key](https://console.cloud.google.com/apis/library/texttospeech.googleapis.com) (turn on the Text-to-Speech API first). The voice is `yue-HK-Standard-A`, a Hong Kong Cantonese voice. Google's free allowance covers small decks easily. The key stays saved in your browser. Audio for a long list is slower, because each word is spoken one at a time.

**Light or dark.** The page follows your computer's setting. The sun and moon button in the corner switches it.

## Characters only Cantonese uses

The writing practice needs stroke data for every character: the shape and order of each stroke. The standard data set has about 9,500 characters from Standard Chinese. It is missing most characters that exist only in written Cantonese, such as 佢, 喺, 咗 and 嘢.

Cantonese Writer fills that gap for the 167 most common of them, including 佢 喺 咗 啱 冇 啲 嚟 咁 哋 㗎 搵 諗 嗰 噉 喎 攞 嗱 黐 啩 孖 餸 冧 踎 揼 劏 𨋢. Each one is put together from strokes of characters that are already in the standard set (喺 is the 口 of 唔 next to a narrowed 係). Nothing is drawn by hand. The full list is in [`stroke-data/targets.tsv`](stroke-data/targets.tsv), and [`stroke-data/README.md`](stroke-data/README.md) explains the method and what is still missing.

If a word has a character with no stroke data at all, the page skips that word and lists it, so you know which cards were not made.

**Decks imported before 24 October 2026** don't know about these extra characters, because Anki keeps the card design from the first import. To get them, make and import a new deck, or copy the current card template into Anki under **Tools → Manage Note Types → Cantonese-xiehanzi → Cards**.

## Who made this

[Jon H. Øistad](https://github.com/joistad/cantonese-writer). It is a Cantonese version of [Anki-xiehanzi](https://github.com/krmanik/Anki-xiehanzi) by krmanik, which makes the same kind of writing cards for Mandarin. The card design and the deck format come from that project. The Jyutping data is from [CantoJpMin](https://github.com/hanleyweng/CantoJpMin) by hanleyweng.

## For developers

The site is static. There is no build step and nothing to install.

```bash
python3 -m http.server
```

Then open http://localhost:8000. GitHub Pages publishes the repository root.

- `index.html` is the start page. `create.html` and `app.js` are the deck builder.
- `dict.js` loads `data/cedict_ts.zip` (CC-CEDICT, unzipped in the browser with [JSZip](https://stuk.github.io/jszip/)) and reads Jyutping from `data/cantojpmin_data.js`. Words missing from CC-CEDICT fall back to `translate.googleapis.com`.
- `anki-export.js` builds the `.apkg` in the browser. [sql.js](https://sql.js.org/) writes Anki's SQLite collection and JSZip packs it with the media from `media/`. If the user gave a Google Cloud Text-to-Speech key, it fetches one MP3 per word into the same package.
- `anki-templates.dat.js` holds the note type (`Cantonese-xiehanzi`) from Anki-xiehanzi, base64-encoded. The writing card uses [Hanzi Writer](https://hanziwriter.org/) and [Anki Persistence](https://github.com/SimonLammer/anki-persistence) for the settings. `scripts/patch-template.js` applies this project's changes to it.
- Stroke data is loaded from the [hanzi-writer-data](https://github.com/chanind/hanzi-writer-data) CDN first and from `stroke-data/<character>.json` when that returns 404, both in the page and on the card. `scripts/build-stroke-data.js` and `scripts/plan-auto-specs.js` generate those files, and `scripts/preview.html` shows them next to a font for checking.

Notes are written with the fields Anki-xiehanzi expects: Simplified and Traditional both hold the Traditional characters, Pinyin holds the Jyutping, and Zhuyin is empty.

## License

The card template comes from Anki-xiehanzi (MIT). Stroke data, including the generated files in `stroke-data/`, is derived from hanzi-writer-data (Arphic Public License / LGPL-3.0). CC-CEDICT is licensed under Creative Commons Attribution-Share Alike 3.0.

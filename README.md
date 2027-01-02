# The models Daylog downloads

Four things are kept here: a small language model ("Understand meaning"), the language files of "Write down what I say", the photo reader of "Photo to calories", and the translator of "Write it in English".

## Understand meaning

The file that [Daylog](https://kishore2494.github.io/daily-pulse/landing.html), a private diary and habit tracker, fetches when somebody switches on "Understand meaning".
It turns a sentence into numbers, so that sentences with a similar meaning can be found, in English, Tamil, Hindi and other languages. It cannot write, and it runs only on the person's own device.
Nothing a person writes is ever sent here: phones only download from this page.

- `models.json` says which model is in use and lists the fingerprint (sha256) of every piece.
- `daylog-words-1.bin.0` to `.5` are the pieces of one 21.5 MB file.

### Where it comes from

- Made from [bekko-embedding-v1-a8m](https://huggingface.co/hotchpotch/bekko-embedding-v1-a8m) by Yuichi Tateno (MIT licence): word list cut to the languages Daylog needs, stored in 4 and 8 bits, trained further.
- Trained further only on public text: [HappyDB](https://github.com/megagonlabs/HappyDB) (CC BY 4.0), [GoEmotions](https://github.com/google-research/google-research/tree/master/goemotions) (Apache 2.0), [Tatoeba](https://tatoeba.org) (CC BY 2.0), OpenSubtitles through [OPUS](https://opus.nlpl.eu), english-to-hinglish (Apache 2.0). The parts for feelings and topics use Lemotif (MIT).
- No diary entry of any Daylog user was used, not even its maker's.

MIT licence, see `LICENSE`.

## Write down what I say

Turns a recording in the diary into text, on the person's own device. A phone downloads only the languages its owner picks. Nothing is ever sent here: neither the recording nor the text.

- `speech.json` lists the 22 language files, the small helper files and the fingerprint (sha256) of every piece.
- `speech/` holds the pieces. They are not kept in this repository: `.github/workflows/pages.yml` fetches them when the page is built, checks each one and cuts it into pieces of 4 MB.
- To pause the feature for everyone, set `SPEECH_OFF` to `'yes'` in `.github/workflows/pages.yml`. Recordings stay on the phone as they are.

### Where they come from

- [TinyASR](https://github.com/dkaraush/tinyasr) by the Telegram team; files from [TelegramMessenger/TinyASR](https://huggingface.co/TelegramMessenger/TinyASR) at revision `0b8ad96c`. Unchanged, only cut into pieces. Apache 2.0, see `LICENSE-APACHE-2.0`.
- They learned mainly from [YODAS v3](https://huggingface.co/datasets/espnet/yodas3) (CC BY 3.0) and other public speech named by TinyASR.
- The file that finds where somebody speaks is [Silero VAD](https://github.com/snakers4/silero-vad) (MIT).
- No recording of any Daylog user was used.

## Photo to calories

Suggests which dish is on a photo of a plate, on the person's own device. Daylog downloads it once, after a tap. Nothing is ever sent here: neither the photo nor the dish.

- `food.json` names the file in use and lists the fingerprint (sha256) of every piece.
- `food-eye-2.bin.0` to `.13` are the pieces of one 54.7 MB file.

### Where it comes from

- Made from [SigLIP 2 base patch32-256](https://huggingface.co/google/siglip2-base-patch32-256) by Google (Apache 2.0, see `LICENSE-APACHE-2.0`). Changed: only the picture half is kept, it is rounded to 4 bits, and the names of 295 dishes are stored as finished lists of numbers.
- Not trained further. The rounding was tuned on about 400 public photos of food; no photo of any Daylog user was used.
- It suggests a dish, never an amount. The calories in the app come from a table made from the USDA's FNDDS (public domain), not from this file.

## Write it in English (testing)

Turns what somebody said in Tamil into English, on the person's own device. Daylog downloads it once (about 28 MB), after the person picks English. Nothing is ever sent here: neither the Tamil nor the English.
It makes mistakes: in our test with 60 made-up spoken sentences 46 kept their meaning. So the app keeps the Tamil beside it.

- `english.json` names the files in use and lists the fingerprint (sha256) of every piece.
- `english/` holds the pieces. They are not kept in this repository: `.github/workflows/pages.yml` fetches them when the page is built, checks each one and cuts it into pieces of 4 MB.
- To pause the feature for everyone, set `ENGLISH_OFF` to `'yes'` in `.github/workflows/pages.yml`. Texts stay as they were said.

### Where it comes from

- The engine (bergamot-translator) and the Tamil to English model of Firefox Translations by Mozilla, as Firefox downloads them. Unchanged, only packed and cut into pieces. Mozilla Public License 2.0, see `LICENSE-MPL-2.0`. Source code: [mozilla/translations](https://github.com/mozilla/translations).
- Not trained further by us. No text of any Daylog user was used.

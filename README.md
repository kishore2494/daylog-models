# Daylog's small language model

The file that [Daylog](https://kishore2494.github.io/daily-pulse/landing.html), a private diary and habit tracker, fetches when somebody switches on "Understand meaning".
It turns a sentence into numbers, so that sentences with a similar meaning can be found, in English, Tamil, Hindi and other languages. It cannot write, and it runs only on the person's own device.
Nothing a person writes is ever sent here: phones only download from this page.

- `models.json` says which model is in use and lists the fingerprint (sha256) of every piece.
- `daylog-words-1.bin.0` to `.5` are the pieces of one 21.5 MB file.

## Where it comes from

- Made from [bekko-embedding-v1-a8m](https://huggingface.co/hotchpotch/bekko-embedding-v1-a8m) by Yuichi Tateno (MIT licence): word list cut to the languages Daylog needs, stored in 4 and 8 bits, trained further.
- Trained further only on public text: [HappyDB](https://github.com/megagonlabs/HappyDB) (CC BY 4.0), [GoEmotions](https://github.com/google-research/google-research/tree/master/goemotions) (Apache 2.0), [Tatoeba](https://tatoeba.org) (CC BY 2.0), OpenSubtitles through [OPUS](https://opus.nlpl.eu), english-to-hinglish (Apache 2.0). The parts for feelings and topics use Lemotif (MIT).
- No diary entry of any Daylog user was used, not even its maker's.

MIT licence, see `LICENSE`.

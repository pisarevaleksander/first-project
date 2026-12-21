# Five Letters

**English** · [Русский](README.ru.md)

[Open the app](https://bukvy-five-ap812.alex-lagom.chatgpt.site)

Five Letters helps you choose your next guess in T-Bank’s Russian word game «5 букв». The interface and guesses are in Russian. All calculations run in your browser, and the app saves your current game in `localStorage`.

## Run locally

Download [index.html](index.html) and open it in a browser. No build step, server, API key, or dependency installation is required.

## How to play

1. Start with КОРАН or НОРКА, or enter your own five-letter Russian word. Play the same word in T-Bank.
2. Tap each letter in the app until its color matches the game. Gray means the letter is absent or you guessed an extra copy. White means the letter belongs elsewhere. Yellow means the letter is in the correct position.
3. Tap **Подобрать следующий ход** (Suggest next guess). If T-Bank rejects a suggestion, tap **Игра не принимает слово** (Game rejects this word).

The solver checks every possible answer against all previous color patterns. Sometimes it suggests a word that cannot be the answer. This lets you test several letters at once and narrow down the remaining options.

## Data

- The dictionary contains 4,031 main entries and 5 backup answers. It is based on [OpenCorpora](https://opencorpora.org/), filtered for nouns, with Ё normalized to Е and additional entries added by hand. The list is licensed under [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/).
- Word weights use frequency bands from [wordfreq](https://github.com/rspeer/wordfreq) under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) and the [2025 answer archive](https://hi-tech.mail.ru/news/125590-otvety-na-igru-5-bukv-ot-tinkoff-na-segodnya/).
- This is an independent project. The built-in dictionary may differ from T-Bank’s word list.

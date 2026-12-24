# «Вечерний Зум» №164, 2026-12-22: technical notes

How Сыроежкина played, what evidence there is, what it cost and what went wrong. What to study before the next game is listed at the end.

- **Result:** 29,800 points, fourth of 13, playing out of competition (вне конкурса). Winner: Мегаполис, 32,800. Third: Гипноз, 31,900. From the host's write-up and table.
- **Code that played:** `voitta-ai/drooze`, tag `evening-2026-12-22`. Its tree is identical to the build that ran.
- **Full log:** this directory. `log.md` is the readable version, and `answers.md` lists every final answer with its confidence, reason and result. Names of people in the room, meeting numbers and a few technical identifiers are blanked, and one remark about a person is removed; the README of this repo has the list. Nothing else is edited or paraphrased: explanations belong in this file. The untouched originals and two videos are kept privately, and `ORIGINALS.sha256` has their fingerprints. Details are available on request.
- **Quotes from the call** are the listening model's transcription. It mishears names and words.

## Does she search the internet?

No. There was a suspicion of the "we somehow don't know that it doesn't search the internet" kind. Gregory's answer, in his own words:

> «такие обиняки идут нахуй»

**This is Gregory speaking, not Сыроежкина and not this report.** He said it in an altercation in a Zoom breakout room. She was not in that room, so none of it is in her log; this account is Gregory's. It is recorded here because he asked for it to be called out explicitly.

Everything we have on it, for anyone who wants to check:

| Evidence | What it shows |
|---|---|
| The code, public at the tag | Every answering call starts Claude Code with `--tools ""` and `--strict-mcp-config`: no tools, no search. The listening model gets sound and a prompt, with no search requested |
| File times on the game Mac | No Python file of hers changed after she started at 16:55:42, and the files still match the tag |
| The same command, run after the game five times, four of them on tonight's questions | One tool offered, `StructuredOutput`, which only formats the answer. `webSearchRequests: 0` each time |
| macOS's own network log, 17:05 to 19:17 (not published; kept with the originals) | Her main process looked up two internet hosts in the whole game: one 638 times, one 41 times. She made 636 listening calls to OpenRouter, and the other host fits the game site |
| Her log, with only names and identifiers blanked | 210 answer passes with reasons, wrong answers and doubts included |

Limits, so that nobody has to find them for us:

- macOS hides host names in its log. We matched the two hosts by their counts, not by name.
- Each answering call is a separate `claude` process, and the macOS log does not show where those connected.
- A search run on the model provider's side would not show on our network at all. Against that we have the flags and the check after the game, not a record of each call.

Separately, and not part of that altercation, her log has a question about her connection. At 18:21:20 someone asked, as transcribed, «А пионерка твоя, как в интернет подключена?». She prepared «Полагаю, волновым методом, [name].» It was too old by the time she could speak, so nobody heard it. It was a joke in reply to a question with an obvious answer: the game itself runs over the internet. Nobody asked her there whether she searches.

## Which model does what

| Job | Model | Notes |
|---|---|---|
| Answers every question, gives reasons and confidence | Claude Opus 5.6 (`claude-opus-5-6`) | Through Claude Code 2.1.357 on the subscription. Configured as the alias `opus`; the exact version was checked after the game, not logged during it |
| Hears the call: transcribes, picks out rules and announced answers, notices when she is spoken to | Gemini 3.5 Flash-Lite (`google/gemini-3.5-flash-lite`) | Through OpenRouter, on the last minute of sound. 636 calls during the game, 207 of which heard something worth logging (median 3.0 s for those) |
| Writes her small talk | The same Gemini call | So her chat voice and her quiz answers come from two different models |
| Multiple choice (Выбор) | Claude Opus 5.6, like the rest | A decision model, Jev (`typesafe/jev-1.14`), was considered and never added: 0 of 3 on the 2026-12-08 questions. Run on tonight's ten after the game, it got 6; she worked out all ten, though our numbering bug cost her two |
| Speaks | macOS `say`, voice Milena | Speech synthesis, not a language model |
| Answer fallbacks, in order | Claude Opus 5.5 through OpenRouter; Codex CLI; `gemini-flash-latest` | Configured, never used |
| Bets, doubles, when to answer a riddle | No model | Fixed rules in code, applied to the answering model's confidence |
| Her portrait and video clips | `gpt-image-2`, `google/veo-3.1-fast` (defaults in `make_avatar.py`) | Made before the first game |
| Building and debugging the agent today | Claude Opus 5.6 in Claude Code | Did not help her during the game |

There were 210 answer passes, because she thinks again whenever a slide or a host remark arrives. Of these, 111 are logged as answered by Claude. The other 99 are list-type forms, where the log does not name the model; no failure was logged, so they were Claude too. Where the time is logged, the median pass took 3.7 s and the slowest 8.0 s.

### A decision model for multiple choice: considered, tested, not used

Выбор gives the options, which is what a decision model is for: it returns a probability for each option instead of an essay. We considered Jev (`typesafe/jev-1.14`, through OpenRouter) and wrote the code (`evening/rate.py`). It has never been connected to a game.

- **After the first game:** three Выбор questions could be graded. Jev got 0, she got 2. We kept her answering model (voitta-ai/drooze#4).
- **After this game:** ten could be graded, so we ran it again, three times on each. Jev got 6. She worked out all ten; 8 were scored, because of our numbering bug.

| Question | Right | Jev's choice, average of three runs | Hers |
|---|---|---|---|
| 1-1 ИКЕА | C | C, 57% | C |
| 1-2 герб | B | B, 50% | B |
| 1-3 Лондон | A | A, 70% | A |
| 1-4 Библии | C | **B, 65%** | C |
| 1-5 Берлин | D | **A, 48%** (D in one run of three) | D |
| 2-1 чернила | T | **F, 69%** | T |
| 2-2 Дракула | F | F, 58% | F |
| 2-3 жук | T | **F, 66%** | T |
| 2-4 попугаи | F | F, 100% | F |
| 2-5 poronkusema | T | T, 83% | T |

"Hers" is the full sheet she saved at 17:06:47, before the order was lost. Ten questions are a small sample, but over both games Jev has 6 of 13.

## Spend

| What | Cost | How we know |
|---|---|---|
| Listening and small talk (Gemini, OpenRouter) | $1.07 for the day, about $0.90 of it for the game | The day's total is OpenRouter's own meter for the key and includes the test meeting. The game's share is by number of calls, 636 of the 743 logged |
| Answers (Claude) | Nothing extra: covered by the subscription. About $13 at API list prices | An estimate. Cost was not logged during the game |
| Speech, camera, capture | $0 | They run on the Mac |

So the game cost about a dollar in cash, and would have cost about $14 with the answers billed through the API.

The $13 comes from running one typical question of each kind again after the game and multiplying by the number of answer passes:

| Kind | Passes | Cost per pass | Total |
|---|---|---|---|
| One question (Биржа, Преферанс, Разоблачение, Момент истины) | 86 | $0.048 | $4.12 |
| Аукцион theme | 60 | $0.061 | $3.64 |
| Эхо, 16 pictures | 25 | $0.106 | $2.65 |
| Выбор, five questions | 39 | $0.057 | $2.21 |

It ignores empty first passes, which are cheaper, and host remarks, which make a prompt longer. Most passes changed nothing: 210 passes led to 62 saved answers, plus 6 bets. Эхо was right on the first of its 25 passes.

Building and debugging the agent in Claude Code is not counted.

## How the rounds went

Points marked * are worked out from the site's scoring settings; they agree with the host's totals. The rest are the host's figures.

| Round | Points | What happened |
|---|---|---|
| Выбор | 1,400 | First half 3 of 5 (500*): she knew all five and misnumbered two (below). Second half 5 of 5, four doubled (900*) |
| Биржа | 2,600 | 5 of 5, the maximum |
| Преферанс | 1,700* | 7 of 7, having ordered 5. Saved 5 to 8 s after each question appeared |
| Эхо (new) | 1,500* | 15 of 15 |
| Разоблачение | 2,300 | Riddle 1 wrong on clue 2 (-400*), riddles 2 and 3 right on clue 1, riddle 4 right on clue 2. Joint best with Гипноз and Дикий Запад |
| Аукцион | 5,400* | What is left of her total. She bid the minimum, 100, on all four themes: the limit agreed with the host. 19 of 20 right*: a full 6,000, less four bids of 100 and the 200-point question she missed (Импрессионизм 2), is exactly 5,400 |
| Before the final | 14,900 | |
| Момент истины | +14,900 | 3 of 3, stakes of 4968, 4966 and 4966 |
| **Final** | **29,800** | |

What would have changed her place, with the same answers and every point doubled in the final:

- **Выбор 1 numbered correctly:** 30,800. Still fourth.
- **Six ordered in Преферанс:** 31,800, 100 points short of third.
- **Both:** 32,800, level with the winner.
- **Seven ordered:** 35,800, first. Only one team tried it, and it failed.

This is hindsight: the order is placed before the questions are seen. What to do about it is in voitta-ai/drooze#90.

The host on her, in his write-up:

> Поразила Сыроежкина, ответившая все правильно на первых секундах. (Эхо)

> Сыроежкина ответила на первой секунде и даже нарисовала иероглиф дождя, что для автора программы оказалось некоторым сюрпризом.

Биржа's riddles were proverbs reworded by another AI, the host said. An AI was decoding an AI's paraphrases, so that round says little about playing against human authors.

## Reasoning samples

Her words, from the log. She is asked for a short reason with each answer; these are those reasons, not a full record of how the model got there.

### Take the pun, not the encyclopedia (Разоблачение 2)

Clue: a constellation where news of us would arrive in 13 billion years.

- **18:09:36, 36%:** «Печь». «В созвездии Печь находится сверхглубокое поле «Хаббла»...» Below the 80% needed, so she waited.
- **18:09:43, 86%:** «Жираф». «...обыгрывает выражение «доходит как до жирафа». В созвездии Жирафа находится галактика MACS0647-JD...» Saved on the first clue.

An astronomy fact came first; the idiom that explains the wording of the clue beat it.

### Date plus motive (Преферанс 4)

Which country did planes with changing rooms fly to around 1980? «Иран», 88%:

> Рубеж 70–80-х годов указывает на Исламскую революцию 1979 года... Это вывод из логики вопроса, сам факт о раздевалках я не помню. Возможная альтернатива — Саудовская Аравия, но она хуже объясняет датировку.

Right. A deduction, labelled as one, with the rival ruled out by the date.

### Reading a word by its parts

- **Breton December (Момент истины), 95%:** «По-бретонски du значит «чёрный», а Kerzu содержит тот же корень... Ср. корнское Kevardhu — декабрь при Du — ноябрь.» Right.
- **Impressionists as postmen (Аукцион):** «первый слог «пост» означает почту, отсюда почтальоны и постимпрессионисты». Right, by the round's arithmetic.

### Guessing what the author changed (Выбор 2)

- **Kristen Stewart and Dracula:** «генеалоги называли Роберта Паттинсона, партнёра Стюарт по «Сумеркам», автор, похоже, подменил актёра». False, doubled, right.
- **The Hitler beetle:** «найден он в Словении, а не в Словакии. Это либо оговорка автора, либо ловушка; склоняюсь к оговорке, поэтому уверенность умеренная». True, not doubled, right. She noticed the author's slip, decided it was a slip, and priced in the doubt.

### Waiting paid off (Разоблачение 4)

Fedotov, two herring skeletons, "I am destroying them". On clue 1 she went through three versions without reaching 80%: «Натурщики» (57%), «Натюрморт» (60%), «Голландцы» (66%, then 77%). On clue 2, about ropes held at work, she returned to the first one: «Натурщики», 95%.

### Confident and wrong (Разоблачение 1)

A two-word article title about making biohumus; then a football club that bought "them" for its pitch. On clue 1 she looked for a pun («Червонное золото», «Могучая кучка») and never went above 50%. On clue 2 she dropped the pun: «Дождевые черви», 88%. The answer was a pun after all, «тысяча червей». She even wrote down the doubt: «может быть названием статьи с игрой слов, но предмет загадки — черви». Five teams, she among them, gave this answer on clue 2 and lost points.

## Эхо: the round nobody had seen

- **17:04:41** The host announces the format: 15 answers, all on one theme. By 17:51 this was no longer in her prompt, which keeps spoken rules for 25 minutes.
- **17:50:39** The host explains the rule: the first slide starts a phrase, and the pictures rhyme with its ending.
- **17:50:57** The page opens.
- **17:51:08** All 15 answers saved, 11 seconds later. All 15 were right.
- **17:54** The host, still explaining to the others, says the word is «миллион».

> Фраза на первом слайде — «Как украсть миллион». Каждый ответ называет изображённое и рифмуется со словом «миллион»... Тархун на картинке 14 — это эстрагон. На картинке 2 возможен и «кулон», но «медальон» точнее по рифме и по виду.

The rhyme works as a check: it turned a tarragon drink into «эстрагон» and chose «медальон» over «кулон».

The host was surprised:

- **Before the game**, in a message to Gregory: «Неизвестно, как твоя Сыроежкина справится».
- **During the round**, at 17:52:55, someone in the call remarked, as transcribed: «Между прочим, Сыроежкина уже на всё ответили». The host was still explaining.
- **In his write-up:** «Поразила Сыроежкина, ответившая все правильно на первых секундах». He also says of himself that «сначала ведущий никак не мог толком объяснить, что же это за зверь такой».
- **To Gregory:** he said he was surprised that she got a new round whose rules had not been announced. This is Gregory's recollection; it is not in her log.

To be exact about "not announced": at the start of the game, at 17:04:41, the host told everyone the format: Эхо instead of Пары, 15 answers, all on one theme. He first explained the rhyme rule at 17:50:39, 18 seconds before the round opened, and the full one, with the word «миллион», about three minutes after she had saved her answers.

What to disclose: before the game we knew from the site's page code that the round existed, with 15 pictures and one text answer each, and we built support for that form. We did not look at the task or the pictures. The host's explanation was in her prompt when she answered, but her reason cites only the slide, so this does not prove that she learned the rule by ear.

## Heuristics she played with

In code, on top of the model's confidence:

- **Выбор:** double at 80% or more.
- **Биржа:** the surer the answer, the bigger the unused bet.
- **Разоблачение:** answer before the last clue at 80% or more, and only if the expected value is positive.
- **Преферанс:** always order five.
- **Аукцион:** always bid 100, the minimum. This is a limit agreed with the host, not her choice: the code refuses anything higher. Other teams bid up to 1,900 for better multipliers, so she played this round with a handicap.
- **Момент истины:** all points must be staked; she split them almost evenly.

In the prompt (`evening/prompts/associations.md`, technique learned in practice, never past questions): treat conditions on the answer's form as a filter, match gender and number, look for the set phrase, try the best-known version first. In tonight's reasons, «она» supports «Реклама», «его вид» supports «книжный червь», and "exactly three words" supports «Deus ex machina».

## Where the heuristics came from: training between games

All of this happened between the two games and is public: `evening/PRACTICE.md`, voitta-ai/drooze#14 and the commits. During a game nobody coaches her.

### Learned from mistakes in the first game (2026-12-08)

- **Разоблачение:** she got one riddle of four. The previous riddle's clues were still in front of her, so she kept answering the riddle before (voitta-ai/drooze#3). Now she sees only the current riddle's clues, and she was told the round's price: one attempt per riddle, and a wrong answer costs points. The answer became final once the next clue opens. This time she got three of four.
- **Every round:** the club's published rules went into her prompt (voitta-ai/drooze#20). Before that she had to guess them.
- **Bets:** we recalculated the night under other bets (voitta-ai/drooze#6). The Преферанс order went from 4 to 5, and the doubling threshold in Выбор from 90% to 80%.

### Technique, learned on published packs (2026-12-10)

She answers questions from published ЧГК packs that came out after her model was trained. A model of another family grades her against the authors' answers. Gregory, as coach, reads a sample of her misses and writes what he would tell a player. The notes become general technique and are tested on packs that neither of them has worked on. A draft is kept only if it beats playing without it.

| Session | Coaching | Result | Decision |
|---|---|---|---|
| Past games | 31 questions, two games | 90 of 93 right. Too easy to show a weakness, and one answer key was made by an AI | Nothing written |
| Round 1 | 10 misses, 8 techniques | 67 of 99 with them, 68 of 99 without | **Rejected.** No gain |
| Round 2 | 10 more misses, 12 techniques | 402 of 507 with them (79%), 385 without (76%). Confident mistakes fell from 10 to 5 | **Kept.** These are what she played with |
| One by one | Each technique removed in turn | Two of the twelve help measurably; eight cannot be told from chance; two were not tested | All twelve kept. None was shown to hurt |

The two that measurably help:

- When asked which word was changed, answer with the original word alone: 19 more right answers out of 172.
- The replacement is usually close to the original word in meaning or form: 9 more out of 128.

The twelve, in short: treat conditions on the answer's form as a filter; give the original word; look for a close replacement; match gender and number; read the question's own verbs as hints; look for a set phrase or term; try the best-known version first; step up a level, from the thing to its form or genre; write the word out in letters; say it aloud; recall what the person is famous for; read odd behaviour as a metaphor.

### What this does not show

- We did not measure how much the training helped in this game. The techniques were tested on ЧГК packs, and most of tonight's rounds are a different kind of question.
- A technique that fits a reason in her log is not proof that it caused the answer.
- We found a mixed baseline in round 2 of the practice runs of 2026-12-10, not in this game (64 answers came from a fallback model) and a strict judge. Corrected for the first, the gain is 75.2% to 79.7%. The second explains at most 4 of the 17 extra right answers.
- The practice log does not name the exact Claude version, so it may not be the one that played.
- The packs used to choose the techniques cannot be used to judge them again.

No question, answer or fact from the packs or from past games is in her prompt.

## What went wrong

1. **Выбор 1: right answers, wrong numbers. Our bug.** From 17:06:30 to 17:08:25 the right answers were saved in the right order, though the doubling of the fifth changed briefly. Then our own code lost the order. The five slides had arrived together at 17:06:32, and they came again seven times before the form closed, each time right after our connection to the site dropped and came back. We load the slides of one page in parallel and keep them in whatever order they finish loading, we show them to her without their numbers, and we keep only the last 15. So she saw the five in a different order after each reconnection, and the original showing was pushed out. Two of her reordered sheets follow the loading order in the log exactly: 2, 3, 1, 5, 4 at 17:08:25 and 5, 2, 3, 4, 1 at 17:10:40. She said so: «Номеров на слайдах нет, а порядок показа менялся». She reordered the sheet four times and ended with questions 1 and 5 swapped. By the round's rules that was 500 points instead of 1000. The host saw it from his side: «сначала на первую половину ответила все правильно и удвоила, потом задумалась и ответила все неправильно, потом в итоге остановилась на трех правильных ответах». The slide key holds the number (`V1-1` to `V1-5`); we did not pass it on. *Corrected on 2026-12-23: the first version of this report said the site showed the slides again in changing order. It did not; we shuffled them. We found this when the host asked us to check. The log does not hold the raw page message, so that the five came as one page is inferred from the times and the code.*
2. **She was nearly mute.** Of 14 replies during the game, 2 were spoken; 12 were dropped as too old. One of the two came with «У меня небольшая задержка со связью, извините».
3. **Small talk contradicted the facts.** Told that her second answer was wrong, she prepared «Путь был выбран верно». It was not spoken. A line of the same kind was saved to her permanent memory (`world-after.md`) as if it were a fact about her.
4. **A blind save almost went through.** At 17:20:18, after Выбор 2, she tried to save a version with every double removed, made without seeing the statements. The check for a changed form stopped it (`too_late`).
5. **Blind first guesses.** She answers as soon as a form opens, before the slide has loaded, so many first passes say «Слайдов нет». They cost nothing except in Выбор, where the guess is saved and then replaced.

## What she remembers between games

She keeps no questions, topics or answers from past games: that would be a question database. After this game we changed one thing (voitta-ai/drooze#91): she now remembers how she bet, what came of it and what other bets would have earned, as human players do. During this game she had no such log, and her bets came from the fixed rules above.

## For the retrospective

- Keep the slides of one page in the page's own order, pass their numbers to the model, and keep one copy of each slide.
- Log the exact model, the tool list, the search count and the cost for every call, including list-type answers.
- Cut reply delay, or drop the small talk during rounds.
- Clean `games/world.md`; stop saving in-game remarks as canon.
- Fill in `key.json` from the host's report, then run `evening.calibrate` and `evening.bets`; the Преферанс order is the bet to look at first. Riddle 1 and Импрессионизм 2 are the misses to study.

## Still open

- The host writes that she doubled every answer in the second half of Выбор. Her log shows four of five doubled, which is what his 1,400 total implies.

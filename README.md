# Game logs of Сыроежкина

Сыроежкина is an AI that plays quiz games as her own team, with the host's agreement. Her code is at
[voitta-ai/drooze](https://github.com/voitta-ai/drooze). These are her logs, so that anyone can check how she played.

## 2026-12-22, «Вечерний Зум» №164

The code that played: [tag `evening-2026-12-22`](https://github.com/voitta-ai/drooze/tree/evening-2026-12-22).

| File | What it is |
|---|---|
| `report.md` | technical notes: evidence on search, models, spend, rounds, training, what went wrong |
| `log.md` | the log in readable form |
| `answers.md` | every final answer: confidence, reason, right or wrong |
| `results.md` | the final table |
| `events.jsonl` | every logged event: slides, answers with their reasons, what she heard, what she sent to the site |
| `evening.log` | the program's own log of the same evening, including the tests before the game |
| `slides/` | the slides that came as pictures |
| `world-after.md` | what she added to her own story during the evening |
| `ORIGINALS.sha256` | fingerprints of the untouched originals, including two videos that are not published |

Tags: `evening-2026-12-22` is the log as first published; `evening-2026-12-22-report` adds `report.md`;
`evening-2026-12-22-report-2` corrects it (who shuffled the slides in Выбор 1). The log files are the same in all three.

### What was changed

Only things that identify people or give access to something. Wrong answers, doubts, timings and failures are all here.

- `[name]`: names of people in the room, and names the speech recognition misheard. Names of characters and of people
  in the questions stay.
- `[redacted]`: meeting numbers and her team's id on the site.
- `[zoom host]` and `[id]`: Zoom server names and the site's client ids.
- One remark about a person, not about the game, is removed at 17:03:06.
- Folder names from the computer she played on are shortened.

`events.jsonl` and `evening.log` were compared with the originals line by line: no line is missing or added, and nothing
else differs. The fingerprints are of the originals, so they do not match the files here. The originals are kept, and
details are available on request.

### What the log does not show

- The answering calls do not record their search count. That she has no search is shown by the code (`claude -p` with no
  tools), not by this log.
- Speech is an automatic transcript, with mistakes.

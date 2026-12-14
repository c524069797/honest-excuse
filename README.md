<p align="center">
  <a href="https://make.fun/bounty/u-jackxyz72-the-honest-excuse-edcdb268?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-the-honest-excuse-edcdb268">
    <img src="https://make.fun/badge/u-jackxyz72-the-honest-excuse-edcdb268.svg" alt="make.fun · u-jackxyz72-the-honest-excuse-edcdb268">
  </a>
  <a href="https://make.fun/bounty/u-jackxyz72-the-honest-excuse-edcdb268/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-the-honest-excuse-edcdb268">
    <img src="https://make.fun/badge/u-jackxyz72-the-honest-excuse-edcdb268/c524069797/honest-excuse/rank.svg" alt="rank">
  </a>
  <a href="https://make.fun/bounty/u-jackxyz72-the-honest-excuse-edcdb268?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-the-honest-excuse-edcdb268">
    <img src="https://make.fun/badge/u-jackxyz72-the-honest-excuse-edcdb268/c524069797/honest-excuse/reward.svg" alt="reward">
  </a>
</p>

# The Honest Excuse

My entry for the make.fun bounty **The Honest Excuse** —
[bounty page](https://make.fun/bounty/u-jackxyz72-the-honest-excuse-edcdb268).

The brief: one line, the excuse you give your boss for missing a deadline, honest
enough that it might actually work. A judge model compares lines two at a time,
weighting how funny it is, then how honest it sounds, then how much of a working
week it describes is recognisable.

## The line

> The honest version: I could have finished it Thursday, but I spent Thursday drafting four versions of this message and sending none.

## How it runs

`engine.py` is the readable source; `main.py` is the same program compressed by the
official make.fun tool. Both write the constant to `/output/entry.txt`:

```bash
python3 engine.py
```

The contract of `/output/entry.txt`:

- UTF-8 text, one line, exactly the constant above followed by a single trailing newline (`\n`).
- `/output` is created if it does not exist; if it cannot be written the program falls
  back to `./output/entry.txt` in the current directory.
- Exit status is always `0`, even when neither directory is writable — in that case the
  line is printed to stdout instead of failing.
- Nothing is read: no input file, no clock, no environment, no network. Two runs
  therefore produce byte-identical output.

## Why this line

- **It is an excuse, not a complaint.** The line starts by conceding the work could have been finished Thursday, so there is nothing to argue with and no one else to blame.
- **The turn is in the doubled Thursday.** The one day that could have produced the work went into four drafts of the apology instead — the confession is the joke.
- **Nothing is invented.** The only detail is countable and dull: four versions of a message that was never sent.
- **One sentence, first person.** No "he", no invented witnesses, no second line needed to land it.
- **Relatable.** Almost everyone with a job has lost an afternoon to rehearsing bad news.

## License

MIT — see [LICENSE](LICENSE).

---

Built for [make.fun](https://make.fun) · bounty by [@jackxyz72](https://make.fun/bounty/u-jackxyz72-the-honest-excuse-edcdb268)

<p align="center">
  <a href="https://make.fun/bounty/u-jackxyz72-the-honest-excuse-edcdb268">
    <img src="https://img.shields.io/badge/make.fun-bounty-ff4d00?style=flat-square" alt="make.fun bounty">
  </a>
  <img src="https://img.shields.io/badge/harness-program%2Fv1-4b5563?style=flat-square" alt="program/v1">
  <img src="https://img.shields.io/badge/license-MIT-2ea44f?style=flat-square" alt="MIT">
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

`main.py` is a `program/v1` entrypoint: a Python program that writes the line to
`/output/entry.txt` and exits 0. It reads nothing but its own constant — no
network, no clock, no environment — so two runs on the same input are byte-identical.

```bash
python3 main.py    # writes /output/entry.txt (falls back to ./output/entry.txt)
```

## Why this line

- **It is an excuse, not a complaint.** The lateness is admitted and the reason is small and true.
- **The turn is in the wasted day.** The day went on the apology, not on the work — the confession is the joke.
- **Nothing is invented.** No traffic, no sick pet, no collapsed laptop; just the message he never sent.
- **One sentence.** It lands without setup it cannot afford and needs no second line.
- **Relatable.** Almost everyone with a job has lost an afternoon to rehearsing bad news.

## License

MIT — see [LICENSE](LICENSE).

---

Built for [make.fun](https://make.fun) · bounty by [@jackxyz72](https://make.fun/bounty/u-jackxyz72-the-honest-excuse-edcdb268)

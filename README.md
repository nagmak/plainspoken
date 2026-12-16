# plainspoken

A Claude Code skill for developers who have to review what Claude writes. It makes explanations easier to read and code changes easier to check.

I built it because I kept getting reports I couldn't follow about code I was supposed to approve. Every fact in them was true, and I still didn't know what had changed or which file to open.

## What changes

This is how Claude opened a report on [a real pull request](https://github.com/nagmak/siftly-price-tracker/pull/28):

> F06b is ready for your line-by-line read in PR #28. It's High tier and I won't merge it. All 342 tests pass, with lint, the secret scans and `supabase db lint` clean. Start with the migration, commit `6eef3c8`.

This is the same report rewritten to the skill's rules:

> The price tracker now remembers how each store behaved on earlier runs. Until now every run started fresh, so it kept calling stores that had asked us to slow down, and nobody would notice a store that had been broken for days.

The rewrite goes on to ask for one decision, then names three places to read and what to check in each. [See both versions](references/example.md).

## What it asks of Claude

- **Write for a capable developer who wasn't there.** Say what changed and why before any label, hash or test count.
- **Leave things out.** Drop whole points instead of squeezing them all in.
- **Say where to read first**, and what hasn't been proven.
- **Put correctness first, then clarity, then brevity.** Bad input should never become a believable wrong answer.
- **Build one reviewable slice, then stop.** That means about 3 source files and 200 lines of new logic.

The full rules are in [SKILL.md](SKILL.md).

## Install

```bash
git clone https://github.com/nagmak/plainspoken.git ~/.claude/skills/plainspoken
```

Claude often skips skills on simple questions, so add this to `~/.claude/CLAUDE.md` as well:

```markdown
## Writing and code
- In every coding session, load the `plainspoken` skill before your first explanation, plan, report or code change, and follow it.
```

Then start a new session. To update, run `git pull` in the skill's folder.

## Make it yours

The first time it runs, the skill asks you three questions:

1. How much should it explain: are you newer to this, experienced, or an expert?
2. Should it use plain words first, or standard technical terms?
3. When a feature is too big for one review, should it stop after each part or keep going?

Your answers are saved in `~/.claude/plainspoken.md`, along with the size limit for each part. Edit that file whenever you like, or tell Claude what to change. Updating the skill won't touch it.

The defaults suit an experienced developer who reviews closely, because that's who I built it for.

## Does it work?

I gave Claude the same tasks with and without the skill, on copies of my own project:

| Task | Without | With |
|---|---|---|
| Report on a finished feature | 351 words | 290 words |
| Explain a database setting | 337 words | 193 words |
| Plan a feature | 716 words | 417 words |
| Build a feature: source lines to review at once | 319 in 8 files | 98 in 2 files |

In the last row, Claude built the whole feature without the skill. With it, Claude stopped after the first of four parts.

Treat these as examples, not a benchmark. Each is a single run on one Python project, on my own setup, and I kept editing the skill between them. An early version also made the code too trusting: it reported price drops that never happened when given bad input. That is why correctness now comes first.

## Where the ideas came from

- [ASD-STE100](https://www.asd-ste100.org/), the simplified English used in aircraft maintenance manuals: one topic per paragraph, one name per thing. This project isn't affiliated with it.
- [Becoming a better writer in tech](https://blog.pragmaticengineer.com/becoming-a-better-writer-in-tech/) by Gergely Orosz: write for a specific reader and value their time.
- [SimpleEnglish](https://github.com/AminBlg/SimpleEnglish) by AminBlg: don't use names you made up during the session. It's a good choice if you mainly want help writing documentation.
- Paul Graham's essays on writing, especially [Write Like You Talk](https://www.paulgraham.com/talk.html).

The skill was written with Claude and shaped by the replies that annoyed me most. If one of its replies annoys you, open an issue and paste it in.

## License

[MIT](LICENSE)

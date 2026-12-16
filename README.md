# plainspoken

**You're the one who approves the code. This skill makes Claude write for you.**

It's a Claude Code skill that covers the whole handover from Claude to the person reviewing: what Claude says, the code it writes, and how much it hands you at once.

## Why I built it

Claude would finish a feature and send me a report I couldn't follow. Every fact in it was true, and I still didn't know what had changed, which file to open, or why. The same four things kept going wrong:

- It explained too much.
- It explained hard ideas with even harder ones.
- Its examples and code were more elaborate than anything I'd write at work.
- It gave me too much code to review in one go.

I'm an experienced developer. I don't need the basics explained, and I don't want a lecture on architecture either. I wanted a colleague who tells me what changed, what I need to decide and where to look first.

## What changes

This is how Claude opened a report on [a real pull request](https://github.com/nagmak/siftly-price-tracker/pull/28):

> F06b is ready for your line-by-line read in PR #28. It's High tier and I won't merge it. All 342 tests pass, with lint, the secret scans and `supabase db lint` clean. Start with the migration, commit `6eef3c8`.

This is the same report rewritten to the skill's rules:

> The price tracker now remembers how each store behaved on earlier runs. Until now every run started fresh, so it kept calling stores that had asked us to slow down, and nobody would notice a store that had been broken for days.

The rewrite goes on to ask for one decision, then names three places to read and what to check in each. [See both versions](references/example.md).

## What it asks of Claude

- **Write for a capable developer who wasn't there.** Say what changed and why before any label, hash or test count.
- **Keep the message short, and say what was left out.** You can ask for anything it names.
- **Say where to read first**, and what hasn't been proven.
- **Put correctness first, then clarity, then brevity.** Bad input should never become a believable wrong answer.
- **Settle what you meant before building**, and say so if there's a simpler way.
- **Build one reviewable part, then stop.** That means up to 200 lines of new logic, in any number of files.
- **Never shorten the things that matter:** warnings before data is deleted, failed checks and real doubts.

The full rules are in [SKILL.md](SKILL.md), and the coding rules are in [references/coding.md](references/coding.md).

## How it's different

Most writing skills stop at the words, and most coding skills stop at the code. Plainspoken treats the explanation, the code and the size of the change as one problem, because a clear report on 2,000 lines still leaves you 2,000 lines to review.

Three things in it that I didn't find together anywhere else:

- **A reading order.** Each report names the function to open first, what to check there, and what the tests don't prove.
- **A stopping point.** Claude builds one part you can review, shows that it works, and waits for you.
- **Your level.** It asks how much you want explained and remembers the answer, and that never lowers the bar for correct code.

If you only need part of this, these are good:

| If you want | Try |
|---|---|
| Documentation in strict plain English | [SimpleEnglish](https://github.com/AminBlg/SimpleEnglish) |
| The shortest possible replies | [caveman](https://github.com/JuliusBrussee/caveman) |
| Replies that always start with your next action | [i-have-adhd](https://github.com/ayghri/i-have-adhd) |
| Simpler code and smaller edits | [andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) |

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

## What it costs

The main file adds about 1,600 tokens to a session. The coding rules add about 950 more, and load only when Claude is about to plan or change code. A sample report adds about 900 the first time Claude reports a larger change in a session. These are estimates, at four characters per token.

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

I also tried six situations where a skill about short, small work could go wrong. Asked to drop a database table, Claude said what data would be lost and waited. Given a vague request, it said how it read the request and asked one question. It made a small, clear change without asking anything. It fixed a planted bug after writing a test that failed, gave a full-length walkthrough when asked for one, and said which tests it hadn't run.

Treat these as examples, not a benchmark. Each was run once, on one Python project, on my own setup. I've since shortened the rules by about a third, and have only tried one small coding task on the shorter version. An early version also made the code too trusting: it reported price drops that never happened when given bad input. That is why correctness now comes first.

## Inspiration

The starting point was my own pull request, the one shown above. These shaped the rules:

- [ASD-STE100](https://www.asd-ste100.org/), the simplified English used in aircraft maintenance manuals: one idea per sentence, one name per thing. This project isn't affiliated with it.
- [Becoming a better writer in tech](https://blog.pragmaticengineer.com/becoming-a-better-writer-in-tech/) by Gergely Orosz: write for a specific reader and value their time.
- [SimpleEnglish](https://github.com/AminBlg/SimpleEnglish) by AminBlg: don't use names you made up during the session.
- [i-have-adhd](https://github.com/ayghri/i-have-adhd) by ayghri: say where things stand in longer work, and stop changing code after three failed fixes.
- [andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills): settle unclear requests first, reproduce a bug before fixing it, and change only what the task needs.
- Paul Graham's essays on writing, especially [Write Like You Talk](https://www.paulgraham.com/talk.html).

The skill was written with Claude and shaped by the replies that annoyed me most. If one of its replies annoys you, open an issue and paste it in.

## License

[MIT](LICENSE)

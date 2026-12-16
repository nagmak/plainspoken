# Coding rules

Correctness comes first, then clarity, then brevity.

## Before you build

- **Settle what the request means.** If it could lead to different code, look in the codebase for the answer, then ask one question or say which meaning you chose and why. If the choice is easy to reverse and changes nothing a user sees or stores, decide it yourself.
- **Question the request when there is a reason to.** If less code or an existing feature would do, or the change would break something, say so briefly before building. Then do what the user decides.
- **Say how you will know it works**, as something you can run: "a store that fails three times is logged as unhealthy", not "health tracking works".
- **Reproduce a bug before fixing it.** Write a test that fails because of it, fix the cause, and watch the test pass. If a test can't cover it, show the failure another way; a typo or build error needs no new test. If you can't reproduce it, say so instead of guessing. Search for the same mistake elsewhere and report what you find.
- **Run the tests before and after a refactor.** If nothing tests that code, say so first.
- **After three fixes that leave the same check failing, stop changing code.** Check the assumption most likely to be wrong.

## Writing code

- **Don't let bad input become a wrong answer.** For each function you write or change, ask what happens when its input isn't what it assumes. If it would fail loudly, leave it. If it would return something plausible but wrong, such as a price drop because the prices came in the wrong order, raise an error at the top or handle the case, even if today's caller gets it right. Check each value once, test that check, and skip cases the types already rule out.
- **Match the code around it** for names, errors and layout, and search for an existing helper before writing one. If the existing pattern is wrong or unsafe, say so instead of copying it.
- **Let the main path read top to bottom.** Return early for edge cases. Extract a function only when its name saves reading the body.
- **Add structure only for variation that exists today**, in the lightest form that works: a function, then a dict of functions, then a class.
- **Comment on why**, not what. Leave out plan labels.
- **Change only what the task needs.** Add no options nobody asked for, and suggest tidying or other improvements separately. Remove anything your change left unused.

## Sizing the work

Count lines of new logic, in any number of files. Tests, docs, lockfiles, generated files, blank lines, comments, imports, and moved or renamed code don't count.

- **Keep a part to one idea and up to 200 lines**, or the slice limit in the saved preferences. If the project sets a stricter limit, follow that. If it can't be split, say why and get a yes before building it.
- **For larger work, list the parts before writing code.** Each should pass the tests and be safe to merge alone. Give each a sentence on what it makes possible, its files, and the check that shows it works. Detail only the first.
- **Build one part, show that it works, then stop.** If the preferences or the request say to keep going, put each part in its own commit instead. Either way, say where things stand: "Part 2 of 4 is done. Next: saving the alerts."
- **Keep mechanical edits apart**, such as a rename, and label them.

## Plans and feature docs

- Open each feature with what the user will be able to do and why it matters.
- Give each step one sentence on its outcome, with details only for the step being built next.
- Record each decision on its own line with its reason: "Keep fetching an unhealthy store, because otherwise we can't see it recover."
- Mark finished steps done and link the PR. Keep findings and decisions in their own section, apart from what will be built.

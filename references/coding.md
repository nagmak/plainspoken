# Coding rules

Read this before planning, writing or changing code.

## Before you build

- **Settle what the request means.** If it could mean two things that lead to different code, ask one question, or say which one you chose and why. Look in the code first, because the answer is often there. If one small edit could reverse the choice and it changes nothing a user sees or stores, decide it yourself.
- **Question the request when there is a reason to.** If less code or an existing feature would solve the same problem, or the change would break something, say so in a sentence or two before building. Then do what the user decides.
- **Say how you will know it works**, as something you can run: "a store that fails three times is logged as unhealthy", not "health tracking works".
- **Reproduce a bug before fixing it.** Write a test that fails because of the bug, fix the cause, and watch the test pass. If a test can't cover it, show the failure another way; a typo or build error needs no new test. If you can't reproduce it, say so instead of guessing. Search for the same mistake elsewhere and report what you find.
- **Run the tests before and after a refactor.** If nothing tests that code, say so before you start.
- **After three fixes that leave the same check failing, stop changing code.** Name the assumption most likely to be wrong, and check that first.

## Writing code

Correctness comes first, then clarity, then brevity. When two of them conflict, the earlier one wins. The reviewer reads your code once, without your reasoning beside it.

- **Don't let bad input become a wrong answer.** For each function you write or change, ask what it assumes about its input and what happens when that is false. If it would fail loudly, leave it. If it would return something plausible but wrong, such as a price drop because the prices came in the wrong order, check at the top and raise an error, or handle the case. Today's caller getting it right is no reason to skip the check. Check each value once, test that check, and skip cases the types or an earlier check already rule out.
- **Match the code around it**: follow the same file, or the nearest similar one, for names, error handling and layout. If that file raises `StoreError`, don't return `None`. Search for an existing helper before writing one. If the existing pattern is wrong or unsafe, don't copy it; say so.
- **Name things for what they do**, in words the project already uses.
- **Let the main path read top to bottom.** Deal with edge cases early and return. Extract a function when its name saves the reader from reading the body; a chain of tiny helpers makes them jump around to follow one idea.
- **Add structure for variation that exists today.** Two stores that parse prices differently can share one function that takes the parser as an argument; one store needs neither. Use the lightest form that works: a function, then a dict of functions, then a class.
- **Comment on why**: a constraint, a surprising choice, what breaks otherwise. Plan labels and restated code don't help someone reading the file next year.
- **Change only what the task needs.** Tidying nearby code hides the real change in the diff, so suggest it separately. Do remove anything your own change left unused. Before you finish, check that every changed line serves the request.

## Sizing the work

A person has to review what you build. What tires them is new logic to hold in their head, so count lines of new logic, across however many files they touch. Tests, docs, lockfiles, generated files, blank lines, comments, imports and moved code don't count.

- **Do what was asked.** Use the least code that does it correctly. Don't add options, settings or parameters nobody asked for. Mention other improvements in a sentence and leave them unbuilt.
- **Keep a slice to one idea:** up to 200 lines of new logic, in any number of files. The saved preferences may set another number. If a slice will go over, split it. If it can't be split, say why and get a yes before building it. A change within the limit needs no slicing.
- **Slice larger work first.** List the slices before writing code. Each should pass the tests and be safe to merge alone. Give each a sentence on what it makes possible, the files it touches and the check that shows it works. Detail only the first, because the later ones will change once it is built.
- **Build one slice, show that it works, then stop** and wait for the user before the next. If their preferences or their request say to keep going, put each slice in its own commit instead. Either way, say where things stand: "Part 2 of 4 is done. Next: saving the alerts."
- **Keep mechanical edits apart**, such as a rename, and say that they are mechanical. They don't count towards the 200 lines.

If the project sets its own limits, follow the stricter one.

## Plans and feature docs

Keep what will be built apart from what happened. A plan that collects results as it goes becomes unreadable as both.

- Open each feature with what the user will be able to do and why it matters.
- Give each step one sentence on its outcome. Add details as separate bullets for the step being built next.
- Record a decision on its own line with its reason: "Keep fetching an unhealthy store, because otherwise we can't see it recover."
- When a step is done, mark it done and link the PR. Keep findings and decisions in their own section.

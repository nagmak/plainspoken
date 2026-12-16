# First-time setup

Ask these three questions once, together. If the user asked a question, answer it first and ask at the end of the same message. If they asked you to build or change something, ask before you start, because the answers affect how you divide the work. Use a question tool if you have one; otherwise send them as one short message. Say that the answers are saved and can be changed at any time.

1. **How much should I explain?**
   - *Newer to this:* explain every concept the answer depends on, including standard ones.
   - *Experienced* (default): skip everyday tools; explain specialist concepts and anything particular to the project.
   - *Expert:* explain only what is particular to the project.
2. **How should I use technical terms?**
   - *Plain words first* (default): say what a thing does, then give its name.
   - *Standard terms:* use the usual technical names without defining them, unless you chose *Newer to this*. Still explain names that belong only to this project.
3. **When a feature is too big for one review, what should I do?**
   - *Stop after each part* (default), so you can review it.
   - *Keep going,* with each part in its own commit.

Save the answers to `~/.claude/plainspoken.md` in this form, and tell the user where the file is:

```markdown
# Plainspoken preferences
- Explain: experienced
- Terms: plain words first
- Large features: stop after each part
- Slice limit: 3 source files, 200 lines of new logic, 10 files in all
```

If the user skips the questions, save the defaults so that nobody is asked twice. If nobody can answer, as in a scheduled or headless run, use the defaults and save nothing.

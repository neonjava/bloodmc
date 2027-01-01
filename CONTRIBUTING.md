# Contributing to BloodMC

Anyone can contribute. You do not have to ask first for small things, and you do
not have to be an expert.

## Ways to help

- **Play and report.** Say what you did, what happened, and what the official
  game does. Add the last lines that the server printed.
- **Fix a bug** or add something that is missing. Look at "What comes next" in
  the [README](README.md), or search the code for `TODO`.
- **Check the code.** No human has verified this project, so careful reading is
  a real help.
- **Improve the texts**, such as this one.

For something big, open an issue first, so that two people do not do the same.

## Set up

You need Linux on x86-64, Clang 16 or newer, and Blood **0.0.28**. Other
versions may not build it. The README says how to build and run the server and
which data files it needs.

```sh
blood check
blood test
blood build bloodmc.main -o bloodmc-server
```

## Send a change

1. Fork the repository and make a branch.
2. Make one change at a time. Small pull requests are easier to check.
3. Run `blood check` and `blood test`. Both must pass.
4. Do the same steps on the official 26.3 server and on BloodMC. The goal is
   100 % vanilla, so say in the pull request what you compared and what still
   differs.
5. Change the "What works" table in the README if your change makes it wrong.
6. Open the pull request and say what it does and why.

## How the code is written

- Everything is in `src/`, one file for each topic. New topics get a new file.
- A file starts with why it exists, what is done, what is missing (`TODO`), and
  where its facts come from.
- Tests stand beside the code: `magic.blood` has `magic_tests.blood`.
- Use plain words for names and comments.

## Rules that protect the project

- **No Mojang code or data.** Do not use decompiled code, and do not add files
  from the game or its server.
- **No code from other servers**, such as Paper, Folia, Spigot or Pumpkin. Their
  licences differ, and this project has none of it.
- Good sources are [minecraft.wiki](https://minecraft.wiki), the official data
  files read on your own computer, and watching the official server run.
- **No secrets** in code, logs or pictures.

## AI tools

You may use them; most of this project was made that way. Say so in the pull
request, and understand and try what you send.

## Licence

What you contribute is under the [Apache License 2.0](LICENSE), like the rest.

Be kind to each other.

# Recall

A small command line study coach built on spaced repetition. You feed it anything you want to
learn then it quizzes you on the right day so it sticks instead of fading. Get a card right and
it comes back later. Miss it and it comes back soon. It remembers what you know cold and what
keeps slipping.

Recall needs no key for its core job. Everything works offline except the optional `learn`
command, which pulls a fact from Wikipedia, and the shared `ask` skill.

## Install

As a real command, from the project folder:

```
py -3 -m pip install -e .
recall quiz
```

Or run it without installing:

```
py -3 -m pip install -r requirements.txt
py -3 -m recall quiz
```

## Sources

| Signal | Source | Key |
|---|---|---|
| Facts for the learn command | Wikipedia (en.wikipedia.org) | none |

## Setup

```
cd recall
py -3 -m pip install -r requirements.txt
py -3 -m recall init          # creates config.toml
```

## Run it

```
py -3 -m recall add "capital of Japan :: Tokyo"   # add a card
py -3 -m recall learn "the water cycle"           # make a card from Wikipedia
py -3 -m recall quiz                              # study what is due
py -3 -m recall show                              # reveal the current answer
py -3 -m recall got                               # you knew it
py -3 -m recall again                             # you missed it
py -3 -m recall stats                             # your deck stats
```

The schedule is a Leitner system. A card climbs boxes one to five as you get it right, and the
days between reviews grow: one, two, four, eight, sixteen. Miss a card and it drops back to box
one.

## Everyday skills

It also does the shared assistant skills: `ask`, `weather`, `remember`, `notes`, `profile`.

## How it is built

```
recall/
  core.py      config, web requests, the model write up, logging
  sources.py   the optional Wikipedia fact lookup
  abilities.py the shared everyday skills (ask, weather, notes)
  learn.py     the learning layer: your cards and their schedule
  brain.py     Recall's identity, the quiz, and the card commands
  cli.py       the commands
```

## Testing

```
py -3 -m pip install -e ".[dev]"
py -3 -m pytest
```

## License

MIT. See the LICENSE file.

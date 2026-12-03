# ML-Arena

[ML-Arena](https://ml-arena.com) is where teachers run machine-learning challenges for their
class, and where anyone can take part in open challenges.

This repository holds no code: it is where you report a problem and ask questions.

## What goes where

| You want to | Go to |
|---|---|
| Report something on ml-arena.com that did not work | [Report a problem](https://github.com/ml-arena/ml-arena/issues/new?template=report.yml) |
| Ask how to do something | [Discussions › Q&A](https://github.com/ml-arena/ml-arena/discussions/categories/q-a) |
| Report a problem with the Python SDK or the `mlarena` command | [ml-arena/mlarena-sdk issues](https://github.com/ml-arena/mlarena-sdk/issues) |
| Report a security problem or a way to cheat | [privately, from the Security tab](https://github.com/ml-arena/ml-arena/security/advisories/new) ([`SECURITY.md`](SECURITY.md)) |

The link *Report it on GitHub* on ml-arena.com opens the form with the page, the time, the
console build and your browser already filled in. You see the whole issue before you submit it,
and you can change anything in it.

## Public code

The platform's code is not public. These repositories are, and take pull requests:
[mlarena-sdk](https://github.com/ml-arena/mlarena-sdk) (the Python SDK and the `mlarena`
command), [mlarena-action](https://github.com/ml-arena/mlarena-action) (the GitHub action), and
the templates [template-agent](https://github.com/ml-arena/template-agent),
[template-challenge](https://github.com/ml-arena/template-challenge) and
[template-course](https://github.com/ml-arena/template-course).

## What a report must not hold

Issues and discussions are public. Never paste:

- a person's email, name or student number;
- a participant's `agent.py` or submission file;
- an author's `env.py`, datasets or hidden test data;
- scores on a hidden leaderboard, and grades;
- a private course's or challenge's content;
- credit balances.

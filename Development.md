## Layout

| Path | What it is |
|---|---|
| `skills/scamwright/SKILL.md` | the skill: the steps the agent follows |
| `skills/scamwright/scripts/sw.py` | the checker, standard library only |
| `skills/scamwright/references/` | `channels.md` (tells per channel), `patterns.md` (scam families and their scripts), `recovery.md` (steps if you already acted) |
| `skills/scamwright/RESEARCH.md`, `LEARNINGS.md`, `CHANGELOG.md`, `TESTS.md`, `evergreen.json`, `evals/` | the self-maintaining layer |
| `tests/test_sw.py`, `tests/test_known_answers.py` | unit tests for `sw.py`; the second file holds real addresses and messages with known answers |
| `.claude-plugin/` | plugin and marketplace manifests |

## Tests

```sh
python -m unittest discover -s tests
```

<!-- outputs: skip (timing varies run to run) -->

```text
Ran 42 tests in 2.418s

OK
```

The tests cover addresses of real companies that must stay quiet and copies that must not, one-time-code texts against requests for a code, saved emails, links inside links, hidden text, damaged input, the rental flags and a real rental listing that must not trigger them.

## Changing the checker

- Keep it standard library only, and keep it offline: no request to any URL.
- A new message flag is one line in `FLAGS`: weight, code, label, regular expression. A new link check goes in `check_url`.
- Add a test with a message that must fire the flag and one that must not.
- Weights of 3 are kept for the signs that settle a case. A code in `HARD` makes the risk `high` on its own; add one only for something no real organisation asks for.
- The `BRANDS` table holds only addresses that were opened and tied to the brand. Its comment has the date.

## Keeping current

The skill is an [evergreen](https://github.com/m4bwav/evergreen-protocol) unit, tier fast. `evergreen.json` holds the next check date. A refresh re-reads FTC, FBI IC3 and national fraud agency guidance, records what changed in `RESEARCH.md`, updates `references/`, and logs it in the changelogs. The last refresh was on 2026-12-22.

## Versions

| Version | Date | Change |
|---|---|---|
| 0.4.0 | 2026-12-22 | the checker knows whose address it is, reads the sender of a saved email and tells a warning from a request; new scams, help lines and money rules |
| 0.3.0 | 2026-12-20 | fake software downloads, hidden text, influence levers |
| 0.2.2 | 2026-12-05 | sw.py fixes found while writing this wiki (tracking ID, raw IP, urgency, wire) |
| 0.2.1 | 2026-12-05 | first research refresh (reporting routes, recovery-scam warning) |
| 0.2.0 | 2026-12-04 | rental flags `owner-away`, `sight-unseen`, `rental-combo` |
| 0.1.0 | 2026-11-18 | first version: skill, references, `sw.py scan` and `url` |

## Security

Report a problem with the plugin as described in [SECURITY.md](https://github.com/m4bwav/scamwright/blob/main/SECURITY.md).

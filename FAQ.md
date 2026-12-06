## Does the checker decide whether it is a scam?

No. `sw.py` prints a risk level and a score as hints. The verdict comes from checking who really sent the message, with web search. A message with no flags can still be a scam, and a pushy fundraising text with flags can be real. See [How verdicts are reached](How-Verdicts-Are-Reached).

## Does it open the link to look?

No. `sw.py url` reads the address as text and never fetches it, and the skill tells the agent not to open the suspicious link. Opening a link with a per-person ID tells the sender your number or address is live.

## Why did a real company's link get flagged?

Some flags are common on real sites too: cheap TLDs such as `.info`, plain `http`, a short path such as `/login` (read as a per-person ID). They weigh 1. Look for the weight-3 findings and check the domain belongs to the sender.

## Why does the risk say `high` when the score is low?

One hard flag (gift cards, crypto, a wire to a "safe account", a request for a code, remote access, a brand on the wrong domain, an `@` trick, punycode or non-ASCII host) makes the risk `high` on its own. See [Red flags](Red-Flags#hard-flags).

## The text says "Reply STOP to unsubscribe". Does that make it legit?

No. The checker lists it as a good sign and adds that scammers copy it. It does not lower the score.

## Does it work in languages other than English?

The checker's patterns are English only. The agent can still reason about a message in another language and search for the sender, but `scan` will match little.

## I already paid. What now?

Tell the agent that first. The skill starts with recovery before the analysis. The steps are on [Recovery and reporting](Recovery-and-Reporting).

## Will the agent report the scam for me?

It tells you where to report for your channel and country. It does not send anything to an outside service without asking.

## Is it only for one agent?

No. It is one skill file and one script. Any agent that can read `skills/scamwright/SKILL.md` and run Python can use it. See [Getting started](Getting-Started).

## How does it keep up with new scams?

The skill re-checks FTC, FBI IC3 and similar guidance on a schedule and records findings in `RESEARCH.md` and lessons in `LEARNINGS.md`. 0.2.1 was the first such refresh. See [Development](Development#keeping-current).

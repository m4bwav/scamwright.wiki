## Does the checker decide whether it is a scam?

No. `sw.py` prints a risk level and a score as hints. The verdict comes from checking who really sent the message, with web search. A message with no flags can still be a scam, and a pushy fundraising text with flags can be real. See [How verdicts are reached](How-Verdicts-Are-Reached).

## Does it open the link to look?

No. `sw.py url` reads the address as text and never fetches it, and the skill tells the agent not to open the suspicious link. Opening a link with a per-person ID tells the sender your number or address is live.

## Why did a real company's link get flagged?

Some findings are common on real sites too: cheap endings such as `.info`, plain `http`. They weigh 1. Look for the weight-3 findings and check that the domain belongs to the sender. A genuine security alert often gets `some`.

## The checker says `low`. Is the message safe?

No. `low` means that little matched. On real scam texts it had not seen, the checker said `low` for 38%, and for 23% of scam emails. Check who sent it.

## Why does the risk say `high` when the score is low?

One hard flag (gift cards, crypto, a wire to a "safe account", cash for a courier, a request for a code, remote access, a brand on the wrong domain, a copy such as `paypa1`, an `@` trick) makes the risk `high` on its own. See [Red flags](Red-Flags#hard-flags).

## The text says "Reply STOP to unsubscribe". Does that make it legit?

No. The checker lists it as a good sign and adds that scammers copy it. It does not lower the score.

## Does it work in languages other than English?

The checker's word patterns are English only. The skill has the agent translate the message first and keep the sender, the links and the numbers as they are. The link checks work in any language.

## I already paid. What now?

Tell the agent that first. The skill starts with recovery before the analysis. The steps are on [Recovery and reporting](Recovery-and-Reporting).

## Will the agent report the scam for me?

It tells you where to report for your channel and country. It does not send anything to an outside service without asking.

## Is it only for one agent?

No. It is one skill file and one script. Any agent that can read `skills/scamwright/SKILL.md` and run Python can use it. See [Getting started](Getting-Started).

## How does it keep up with new scams?

The skill re-checks FTC, FBI IC3 and similar guidance on a schedule and records findings in `RESEARCH.md` and lessons in `LEARNINGS.md`. The last one was on 2026-12-22 (0.4.0). See [Development](Development#keeping-current).

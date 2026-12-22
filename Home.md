<img src="https://raw.githubusercontent.com/m4bwav/scamwright/main/.github/images/logo.png" alt="scamwright logo: a magnifying glass over a fishing hook" width="128">

**scamwright** answers two questions about a text, email, letter, call or web page: is this a scam, and what do I do now? It is an agent plugin made of one skill and a small Python checker, `sw.py`, that needs nothing outside the standard library. This wiki covers v0.4.0.

You paste the message, save the email as a file or describe the call. The agent runs the checker, looks up the real sender, and gives you one of five verdicts with the evidence behind it, the safe next step, a way to check with the sender yourself, and recovery steps if you already clicked, paid or shared something.

## Pages

- [Getting started](Getting-Started): install for your agent and a first check
- [How verdicts are reached](How-Verdicts-Are-Reached): the five verdicts and the rules that decide them
- [Checker commands](Checker-Commands): `sw.py scan` and `sw.py url`, with real output
- [Red flags](Red-Flags): every code the checker emits, with its weight
- [Recovery and reporting](Recovery-and-Reporting): what to do if you already acted, and where to report
- [Privacy](Privacy): what the agent searches for and what it never sends
- [FAQ](FAQ)
- [Development](Development): tests, layout and how the skill keeps current
- [Command list](Command-List): every command of `sw.py` 0.4.1 with its options, from the tool's own help.

Source and issues: [m4bwav/scamwright](https://github.com/m4bwav/scamwright).

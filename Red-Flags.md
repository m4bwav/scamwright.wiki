Every code `sw.py` 0.4.0 can print, taken from its source. The weight is what the code adds to the score. The text is what the checker prints.

## Words in the message (`scan`)

Each code counts once per message, however often it matches. A warning such as "we will never ask for your code" is not counted as a request for the code.

### Weight 3

| Code | Text |
|---|---|
| `gift-card` | asks for gift cards or their numbers |
| `crypto-pay` | asks for crypto payment or a crypto ATM |
| `wire-safe` | wire or 'safe account' transfer |
| `cash-courier` | cash or gold handed to a courier or sent by mail |
| `share-code` | asks for a one-time code, PIN or password |
| `device-code` | asks you to enter a code on a real sign-in page (that signs the sender in) |
| `remote` | asks to install remote-access software |
| `secrecy` | asks for secrecy |
| `blackmail` | threatens to publish pictures or recordings |

### Weight 2

| Code | Text |
|---|---|
| `arrest` | threat of arrest, warrant or legal action |
| `infected` | says your phone or computer is infected or hacked |
| `urgent` | a deadline to act on (the word "urgent" alone weighs 1) |
| `account-lock` | account locked, suspended or unusual activity |
| `unpaid-fee` | small unpaid toll, fee or delivery charge |
| `delivery` | parcel held, missed or needing your address |
| `prize` | prize, grant, loan or refund you didn't expect |
| `overpay` | overpayment or send-back-the-difference |
| `new-number` | family member with a 'new number' |
| `job-easy` | easy job or task earnings |
| `investment` | guaranteed or high investment returns |
| `owner-away` | owner abroad or can't show the place |
| `sight-unseen` | pay before viewing, keys by mail |
| `pay-first` | money before you see or get anything (a payment to reserve something weighs 1) |
| `found-device` | says your lost phone was found (it wants your Apple or Google login) |
| `odd-letters` | letters swapped to slip past filters (capital I for l) |
| `qr` | QR code to pay or sign in with (any other QR code weighs 1) |

### Weight 1

These are common in honest messages too. They only add up.

| Code | Text |
|---|---|
| `gift-card-mention`, `crypto-mention` | mentions gift cards, mentions crypto |
| `p2p-pay` | Zelle, Venmo or Cash App: like cash if you don't know the person |
| `call-number` | tells you to call a number in the message |
| `invoice` | invoice or renewal you may not recognise |
| `money-ask` | asks for an amount of money |
| `verify-details` | asks you to update, confirm or restore something |
| `pretext` | a vague official reason (security, policy, upgrade, suspicious activity) |
| `message-bait` | a message, voicemail or document waits behind the link |
| `login-alert` | a sign-in, payee or payment you are asked to deny |
| `avoid-threat` | says what you lose if you do nothing |
| `chat-move` | moves you to WhatsApp, Telegram or another chat |
| `wrong-number` | friendly 'wrong number' opener |
| `generic-greeting` | generic greeting |
| `click` | asks you to click or tap a link |
| `reply-y` | asks you to reply Y or a keyword |
| `personal-data` | asks for SSN, date of birth or bank details |
| `emotion` | emergency involving a relative |
| `scarcity`, `reciprocity`, `social-proof` | only a few left; they already gave you something; everyone else did it |

## Downloads and commands

| Code | Weight | Text |
|---|---|---|
| `av-off` | 3 | tells you to turn off antivirus or add an exclusion |
| `archive-password` | 3 | archive with a password to open it (hides the contents from virus scanners) |
| `obfuscated-command` | 3 | hidden or scrambled command that downloads and runs code |
| `warning-bypass` | 2 | tells you to click past a security warning |
| `generic-archive` | 2 | download with a generic name such as Release.zip or Software.zip |
| `crack` | 2 | paid software free, cracked or pre-activated |
| `paste-command` | 2 | tells you to paste a command into Run, PowerShell or Terminal |
| `cheat` | 1 | free game cheats |

## Who sent it (a saved or forwarded email)

| Code | Weight | What it means |
|---|---|---|
| `sender-mismatch` | 3 | the name says a brand or agency, the address is a free mailbox |
| `sender-domain` | 3 | the name says a brand or agency, the address is on another domain |
| `auth-fail` | 1 to 3 | the receiving server could not confirm the sender: DKIM alone weighs 1, SPF 2, DMARC 3. Forwarded mail can fail too |
| `link-text` | 2 or 3 | the link shows one site and opens another |
| `sender-link` | 3 | the message speaks for a brand, but its link goes elsewhere |
| `reply-to` | 1 or 2 | answers go to another domain (2 when that is a free mailbox) |
| `attachment` | 2 | a program, an archive or a web page is attached |

The findings about addresses below apply to the sender's address as well.

## Links (`url`, and every link inside `scan`)

| Code | Weight | What it means |
|---|---|---|
| `at-trick` | 3 | an `@` in the address: the real host is the part after it |
| `raw-ip` | 3 | the link goes to a raw IP address, in any spelling a browser takes |
| `brand-mismatch` | 3 | the address names a brand or agency that does not own it |
| `lookalike` | 3 | a name made to be read as a brand: `paypa1`, `arnazon`, one letter changed |
| `fake-suffix` | 3 | starts like a real address: `irs.gov-refund.example` |
| `punycode`, `unicode-host` | 3 or 1 | letters from another alphabet. 3 when mixed with ordinary letters or close to a brand, 1 for a plain foreign-language address |
| `free-host` | 2 | free hosting or a free name: anyone can make the address in minutes |
| `shortener` | 2 | link shortener hides the destination |
| `repo-archive` | 2 | a program archive kept in a code repository's files instead of its releases |
| `brand-name` | 1 | holds a brand's name in a way that is usually the brand's own |
| `redirect` | 1 | carries another address: you may end up there |
| `risky-tld` | 1 | a cheap ending often used in scams (many honest sites use it too) |
| `deep-subdomain`, `many-hyphens` | 1 | four or more dots, three or more hyphens |
| `tracking-id` | 1 | a per-person ID: opening the link confirms that you are there |
| `no-https`, `odd-port` | 1 | plain `http`; a port other than 80 or 443 |
| `unreadable` | 1 | not a readable address |
| `mail-filter` | 0 or 1 | wrapped by a mail filter. 1 when the real link cannot be read out |
| `local-address`, `file-download` | 0 | notes: an address on your own network, a link to a program or archive |

The brand table holds about 85 names, among them PayPal, Amazon, Apple, Microsoft, Google, the big US, UK and Australian banks, the parcel services, the IRS, HMRC, the toll agencies, Coinbase, DocuSign and Ticketmaster. A brand it does not list is not checked.

In `scan`, each link's score counts up to 6 toward the total.

## Text you cannot see

| Code | Weight | What it means |
|---|---|---|
| `hidden-tags` | 3 | text in invisible Unicode tag characters. It is written for the AI that reads the message; the skill shows it to you and never follows it |
| `reversed-text` | 3 | a character that turns the reading direction around, so `invoice_exe.pdf` is really a program |
| `hidden-chars` | 1 | invisible characters inside words (they split words past filters; marketing mail pads with them) |

## Two findings together

| Code | Weight | When |
|---|---|---|
| `script` | 3 | two flags that make a known script: an easy job that moves to a private chat, a new number that asks for money, a virus warning, a legal threat or a prize with a number to call |
| `rental-combo` | 3 | an absent owner and money before viewing |
| `download-lure` | 3 | a program download with a push past the computer's protection |
| `link-lure` | 2 | a problem or a reward, plus a link that is no known official address |

## Good signs

`opt-out` stands for "Reply STOP", "Text STOP", "STOP=END" or "STOP to unsubscribe". Real bulk senders include it; scammers copy it. It does not lower the score.

## Hard flags

These make the risk `high` on their own, whatever the score:

`gift-card`, `crypto-pay`, `wire-safe`, `cash-courier`, `share-code`, `remote`, `sender-mismatch`, `at-trick`, `fake-suffix`, `hidden-tags`, `obfuscated-command`

`brand-mismatch`, `lookalike`, `punycode` and `unicode-host` are hard when nothing speaks for an honest use: a cheap ending, a free host, a word such as "login" or "refund" beside the name, or a name that can only be meant to deceive. In the JSON such a finding carries `"hard": true`.

They match the rule on [How verdicts are reached](How-Verdicts-Are-Reached#rules-that-override-everything): no real bank, agency or company asks for these.

## How good it is

Measured in December 2026 on labelled messages that were kept apart from tuning:

- 38% of scam texts and 23% of scam emails were rated `low`. So `low` is no sign of safety.
- Of 19,683 harmless messages, the ones used for tuning included, 16 got a hard flag.
- None of the 1,000 most visited domains, and 9 of the first 20,000, get a hard "wrong brand" flag.

## Known limits

- The word checks are English only.
- Wording outside the patterns slips past.
- It cannot read a QR code or text inside a picture.

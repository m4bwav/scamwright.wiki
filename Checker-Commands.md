`sw.py` is the checker the skill runs. It lives at `skills/scamwright/scripts/sw.py`, needs Python 3.10 or later, and uses only the standard library. It never fetches a URL: every link check is done on the text of the address.

All output below was printed by `sw.py` 0.4.0 on 2026-12-22. Commands are shown from the repository root.

## Usage

<!-- outputs: skip (usage text from the sw.py docstring, not program output) -->

```text
sw.py scan --text "..." | --file msg.txt | (stdin)   [--json]
sw.py url URL [URL ...]                              [--json]
```

`scan` also takes a saved email with its headers. The word checks know English only, so translate another language first and leave the sender, the links and the numbers as they are.

Both commands exit 0 whatever they find. Read the `risk` line or the JSON, not the exit code.

## scan

`scan` reads a message and reports the red flags it matches, then checks every link it finds. Give the text with `--text`, a file with `--file`, or pipe it on standard input. The skill writes pasted text to a scratch file and uses `--file`, so the message never lands in a project folder.

### A fake toll text

```sh
python skills/scamwright/scripts/sw.py scan --text "TxTag: You have an unpaid toll balance. Pay now: https://txtag-pay.top/pay"
```

```text
risk: high  score: 11  hard red flag: yes
  [2] a deadline to act on   "Pay now"
  [2] small unpaid toll, fee or delivery charge   "unpaid toll balance"
  [2] a problem or a reward plus a link that is no known official address   "txtag-pay.top"
  [1] asks you to click or tap a link   "now: https://"
  https://txtag-pay.top/pay  host=txtag-pay.top  domain=txtag-pay.top  score=4
    [3] names 'txtag' but the domain is txtag-pay.top, not txtag.org, txdot.gov
    [1] .top is a cheap TLD often used in scams (many legit sites use it too)
Heuristic hint only. Verify the sender and domain before giving a verdict.
```

The link names TxTag on a domain that TxTag does not use. That is a hard flag, so the risk would be `high` even with a low score.

### Gift cards and a threat

```sh
python skills/scamwright/scripts/sw.py scan --text "This is the IRS. You owe back taxes. Buy Google Play gift cards and read me the numbers or a warrant will be issued."
```

```text
risk: high  score: 5  hard red flag: yes
  [3] asks for gift cards or their numbers   "Buy Google Play gift cards"
  [2] threat of arrest, warrant or legal action   "warrant"
Heuristic hint only. Verify the sender and domain before giving a verdict.
```

### A rental scam

```sh
python skills/scamwright/scripts/sw.py scan --text "I'm working overseas right now so I can't show you the apartment. Wire the deposit to hold it and I'll mail you the keys."
```

```text
risk: high  score: 11  hard red flag: yes
  [3] wire or 'safe account' transfer   "Wire the deposit"
  [3] absent owner plus pay before viewing   ""
  [2] owner abroad or can't show the place   "overseas right now so I can't show"
  [2] pay before viewing, keys by mail   "deposit to hold it"
  [1] a payment to reserve or hold something   "deposit to hold it"
Heuristic hint only. Verify the sender and domain before giving a verdict.
```

When both rental flags fire, `scan` adds a third finding for the two together (weight 3, no quoted words).

### A saved email

Save the message as a file ("Show original" or "Save as .eml" in most mail programs). This one is in `message.eml`:

<!-- outputs: skip (the example file, not program output) -->

```text
From: "PayPal Support" <billing.paypal@outlook.com>
Reply-To: claims@payments-desk.example
Subject: Your account has been limited
Authentication-Results: mx.example.net; spf=pass; dkim=pass; dmarc=pass
Content-Type: text/html

<p>We limited your account. <a href="https://account-check.example/pp">https://www.paypal.com/restore</a></p>
```

```sh
python skills/scamwright/scripts/sw.py scan --file message.eml
```

```text
risk: high  score: 11  hard red flag: yes
  [3] calls itself 'PayPal Support' but writes from a free outlook.com address   "billing.paypal@outlook.com"
  [3] the link reads paypal.com but goes to account-check.example (newsletters do this through their mail service)   "https://www.paypal.com/restore"
  [2] account locked, suspended or unusual activity   "account has been limited"
  [2] a problem or a reward plus a link that is no known official address   "account-check.example"
  [1] answers go to another domain (payments-desk.example)   "claims@payments-desk.example"
  https://account-check.example/pp  host=account-check.example  domain=account-check.example  score=0
    no offline red flags (still check the domain belongs to the sender)
  https://www.paypal.com/restore  host=www.paypal.com  domain=paypal.com  score=0  known address of paypal
    no offline red flags (still check the domain belongs to the sender)
Heuristic hint only. Verify the sender and domain before giving a verdict.
```

The three checks of the mail servers all passed: the mail really comes from that Outlook address. It is the name in front of the address that lies, and a link that shows one address and opens another.

### A petition text with an opt-out

```sh
python skills/scamwright/scripts/sw.py scan --text "Hey Sam! This is Dana with Civic Voices. Sign the petition today - civicvoices.info/k3Zp Reply STOP to unsubscribe"
```

```text
risk: low  score: 1  hard red flag: no
  good signs (scammers copy these too): opt-out
  civicvoices.info/k3Zp  host=civicvoices.info  domain=civicvoices.info  score=1
    [1] .info is a cheap TLD often used in scams (many legit sites use it too)
Little or nothing matched. That is no sign of safety: check who sent it and what they want.
```

### From standard input

```sh
echo "Dear customer, your account has been locked. Click here to verify your account." | python skills/scamwright/scripts/sw.py scan
```

```text
risk: elevated  score: 5  hard red flag: no
  [2] account locked, suspended or unusual activity   "account has been locked"
  [1] asks you to update, confirm or restore something   "verify your account"
  [1] generic greeting   "Dear customer"
  [1] asks you to click or tap a link   "Click here"
Heuristic hint only. Verify the sender and domain before giving a verdict.
```

### JSON

`scan --json` prints one object with `risk`, `score`, `hard_red_flag`, `flags` (each with `weight`, `code`, `flag`, `match`), `good_signs`, `urls` (each as `url --json` prints it) and `note`.

## url

`url` checks one or more addresses without opening them. It prints the host, the registrable domain (the part to search for), a score and each finding. An address without a scheme is read as `http://`.

### A brand in the wrong domain

```sh
python skills/scamwright/scripts/sw.py url "https://paypal-secure-login.com/x"
```

```text
https://paypal-secure-login.com/x  host=paypal-secure-login.com  domain=paypal-secure-login.com  score=3
  [3] names 'paypal' but the domain is paypal-secure-login.com, not paypal.com, paypal.me
```

### Several at once

```sh
python skills/scamwright/scripts/sw.py url "https://pollsample-research.netlify.app/hd-7/?id=QX7RB2KD" "http://203.0.113.20:8080/login" "https://www.usps.com/"
```

```text
https://pollsample-research.netlify.app/hd-7/?id=QX7RB2KD  host=pollsample-research.netlify.app  domain=pollsample-research.netlify.app  score=3
  [2] free hosting or a free name (netlify.app): anyone can make this address in minutes
  [1] per-person ID in the link: opening it confirms your number or address is live
http://203.0.113.20:8080/login  host=203.0.113.20  domain=203.0.113.20  score=5
  [3] link goes to a raw IP address
  [1] plain http link
  [1] unusual port 8080
https://www.usps.com/  host=www.usps.com  domain=usps.com  score=0  known address of usps
  no offline red flags (still check the domain belongs to the sender)
```

On a free host the domain shown keeps the site's own label (`pollsample-research.netlify.app`), since that is what somebody signed up for. For a raw IP address the `domain` field is the IP itself. Addresses on your own network, such as `192.168.1.1`, are named and not counted. "Known address of" comes from a table of about 85 brands and agencies whose addresses were opened and checked on 2026-12-22.

### Read an address from its end

```sh
python skills/scamwright/scripts/sw.py url "https://irs.gov-refund.example/form" "https://paypa1.com/login" "https://www.irs.gov/refunds"
```

```text
https://irs.gov-refund.example/form  host=irs.gov-refund.example  domain=gov-refund.example  score=3
  [3] reads like irs.gov but the domain is gov-refund.example
https://paypa1.com/login  host=paypa1.com  domain=paypa1.com  score=3
  [3] 'paypa1' is made to be read as 'paypal'
https://www.irs.gov/refunds  host=www.irs.gov  domain=irs.gov  score=0  known address of irs
  no offline red flags (still check the domain belongs to the sender)
```

What stands directly before the first single slash decides who owns an address, so read the name from its right end. `irs.gov-refund.example` belongs to `gov-refund.example`. The second address has a 1 where PayPal has an l.

### A link inside a link

```sh
python skills/scamwright/scripts/sw.py url "https://nam02.safelinks.protection.outlook.com/?url=https%3A%2F%2Fpaypa1.com%2Flogin&data=05"
```

```text
https://nam02.safelinks.protection.outlook.com/?url=https%3A%2F%2Fpaypa1.com%2Flogin&data=05  host=nam02.safelinks.protection.outlook.com  domain=outlook.com  score=3  known address of microsoft
  [3] 'paypa1' is made to be read as 'paypal'
  [0] wrapped by a mail filter; the real link is https://paypa1.com/login
```

Mail filters and redirects carry the real address inside their own. The checker reads it out and checks that one too.

### The @ trick

```sh
python skills/scamwright/scripts/sw.py url "https://www.chase.com@evil.example/login"
```

```text
https://www.chase.com@evil.example/login  host=evil.example  domain=evil.example  score=3
  [3] '@' in the address: the real host is evil.example, not 'www.chase.com'
```

### JSON

```sh
python skills/scamwright/scripts/sw.py url --json bit.ly/3xYz
```

```text
[
  {
    "url": "bit.ly/3xYz",
    "host": "bit.ly",
    "registrable": "bit.ly",
    "score": 2,
    "findings": [
      {
        "weight": 2,
        "code": "shortener",
        "flag": "link shortener hides the real destination"
      }
    ]
  }
]
```

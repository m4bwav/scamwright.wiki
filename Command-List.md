<!-- wikiwright commands: written from the tool's own help. Run the command again instead of editing. -->

Every command of `sw.py` 0.4.1, printed from the tool's own help.

| command | what it does |
|---|---|
| [`scan`](#scan) | red flags in a message or saved email, with the reason for each |
| [`url`](#url) | what a link's address gives away, without opening it |

## scan

Red flags in a message or saved email, with the reason for each

<details><summary>Usage and options</summary>

```text
usage: sw.py scan [-h] [--text TEXT] [--file FILE] [--json]

options:
  -h, --help   show this help message and exit
  --text TEXT
  --file FILE
  --json
```

</details>

## url

What a link's address gives away, without opening it

<details><summary>Usage and options</summary>

```text
usage: sw.py url [-h] [--json] urls [urls ...]

positional arguments:
  urls

options:
  -h, --help  show this help message and exit
  --json
```

</details>

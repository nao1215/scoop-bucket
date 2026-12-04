# scoop-bucket

[![Tests](https://github.com/nao1215/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/nao1215/scoop-bucket/actions/workflows/ci.yml) [![Install](https://github.com/nao1215/scoop-bucket/actions/workflows/install.yml/badge.svg)](https://github.com/nao1215/scoop-bucket/actions/workflows/install.yml) [![Excavator](https://github.com/nao1215/scoop-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/nao1215/scoop-bucket/actions/workflows/excavator.yml)

A [Scoop](https://scoop.sh) bucket for nao1215's tools, apps and games on Windows.

```pwsh
scoop bucket add nao1215 https://github.com/nao1215/scoop-bucket
```

```pwsh
scoop install nao1215/rosier
```

## Apps

| App | What it is |
|:--|:--|
| [rosier](https://github.com/nao1215/rosier) | Fast viewer for huge folders of pictures and videos |
| [sqly](https://github.com/nao1215/sqly) | SQL against CSV, TSV, JSON, Excel and more, from a shell |
| [gup](https://github.com/nao1215/gup) | Updates the binaries installed with `go install` |
| [jsonize](https://github.com/nao1215/jsonize) | JSON from command output, files and arguments (`jz`) |
| [truss](https://github.com/nao1215/truss) | Image toolkit for the command line |
| [atago](https://github.com/nao1215/atago) | Tests command line behaviour from plain YAML |
| [himorime](https://github.com/nao1215/himorime) | Performance budgets for command line tools from plain YAML |
| [gomagi](https://github.com/nao1215/gomagi) | Mutation testing for Go |
| [embargo](https://github.com/nao1215/embargo) | Masks secrets and personal data in logs, JSON and text |
| [jose](https://github.com/nao1215/jose) | JOSE (JWT, JWS, JWE, JWK) on the command line |
| [iso8583tool](https://github.com/nao1215/iso8583tool) | Inspects ISO 8583 payment messages |
| [mobilepkg](https://github.com/nao1215/mobilepkg) | Inspects APK, AAB and IPA packages |
| [omokage](https://github.com/nao1215/omokage) | Measures how closely writing matches an author's style |
| [onionscan](https://github.com/nao1215/onionscan) | Investigates sites on the Dark Web |
| [block](https://github.com/nao1215/block) | Toolchain manager for blockchain development |
| [career](https://github.com/nao1215/career) | Résumé and CV as PDF from one YAML file |
| [readme-showcase](https://github.com/nao1215/action-readme-showcase) | Showcase of your repositories for a profile README |
| [gozen](https://github.com/nao1215/gozen) | Makes 2D games from YAML |
| [bsky](https://github.com/nao1215/social-terminal-clients), [msky](https://github.com/nao1215/social-terminal-clients), [mstdn](https://github.com/nao1215/social-terminal-clients), [nstr](https://github.com/nao1215/social-terminal-clients) | Bluesky, Misskey, Mastodon and Nostr in the terminal |
| [rabbitrun](https://github.com/nao1215/rabbitrun), [lottery6](https://github.com/nao1215/lottery6), [succubus-live](https://github.com/nao1215/succubus-live) | Games |

Each app is updated within a few hours of its release: the Excavator workflow reads the latest GitHub release and its `checksums.txt`.

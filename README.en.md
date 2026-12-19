# Humanizer pt-BR

[Português](README.md) · **English** · [Español](README.es.md)

A Claude skill that removes the AI feel from texts written in **Brazilian Portuguese**. It strips dashes used as asides, clichés ("vale ressaltar", "alavancar", "um verdadeiro marco"), formulas such as "não é X, é Y" ("it's not X, it's Y") and general padding, then rewrites in a natural voice without changing the content. It works in **Claude Code** and on **claude.ai**.

Created and maintained by **Alex Camacho Castilho**.

> The skill is built and tested for Brazilian Portuguese. It does not translate: to get a text in Portuguese, translate it first and then humanize it. You can write your request in English, but the skill is told to talk to you in Portuguese.

> Up to v2.0.0 this project was called `humanizer-token-optimizer-pt-br`. The name changed in v3.0.0 because the benchmark showed that the skill does not save tokens: it costs about 60% more per request than Claude without the skill. The gain is in quality and fidelity, not in cost. See [how to upgrade](#upgrading-from-v2).

## What it does

- **Preserves the content.** It does not invent facts, numbers, sources or examples, and does not change how strong a claim is. When the text leans on "experts say" with no source, it warns you instead of making one up.
- **Protects what must not be touched.** Direct quotes, code, URLs, e-mails, @mentions, #hashtags, names and brands (P&D, Johnson & Johnson), numbers, dates, ranges (10-20) and technical or legal terms are copied unchanged.
- **Cuts AI tells with judgment.** It removes formulas, stock openings and closings and padding, but keeps the claims of the original and the technical use of words ("otimizar a query" stays where it is).
- **Delivers only the text.** No preamble, no "I can adjust it if you like" and no list of changes. The final text is usually shorter than the original.
- **Adjusts to the channel.** LinkedIn, Instagram, X, corporate e-mail, blog, WhatsApp and press release.

## Example

| Before | After |
|---|---|
| Não é só um app de notas — é um verdadeiro aliado que organiza suas ideias. | O app de notas organiza suas ideias. |
| O time — que já estava sobrecarregado — recusou. | O time, já sobrecarregado, recusou. |
| Vale ressaltar que os resultados foram positivos. | Os resultados foram positivos. |

## Installation

### Claude Code (plugin)

Inside a Claude Code session:

```
/plugin marketplace add alexccastilho/humanizer-pt-br
/plugin install humanizer-pt-br@alexccastilho-humanizer
```

Or from the terminal:

```bash
claude plugin marketplace add alexccastilho/humanizer-pt-br
claude plugin install humanizer-pt-br@alexccastilho-humanizer
```

To update later: `claude plugin marketplace update alexccastilho-humanizer`.

### Claude Code (manual)

Copy the `skills/humanizer-pt-br` folder to `~/.claude/skills/` (applies to every project) or to `.claude/skills/` inside a project. The skill loads in the next session.

```bash
git clone https://github.com/alexccastilho/humanizer-pt-br.git
cp -r humanizer-pt-br/skills/humanizer-pt-br ~/.claude/skills/
```

### claude.ai

1. Download `humanizer-pt-br.zip` from the [latest release](https://github.com/alexccastilho/humanizer-pt-br/releases/latest).
2. Check that code execution is enabled in your account (skills depend on it).
3. In [Customize > Skills](https://claude.ai/customize/skills), upload the ZIP without extracting it.

If an earlier version with the same name is already there, replace it with the new one. Skills on claude.ai and in Claude Code do not sync with each other.

To build the ZIP from source: `python scripts/build_zip.py` (output in `dist/`).

## How to use

1. [Install the skill](#installation) and open a new session.
2. Ask in your own words and paste the text. You do not need to mention the skill's name.
3. Copy the reply: it contains only the rewritten text. If a `Falta fonte:` ("source missing") line appears at the end, that passage cites "experts" or "studies" without saying which. Add the source or cut the claim.

The skill is triggered on its own when you ask to humanize a text, remove the AI feel, make it more natural or adapt it to a channel. It also recognizes complaints such as "parece ChatGPT" (sounds like ChatGPT), "tá muito formal" (too formal) or "não tá com a minha cara" (doesn't sound like me).

### Sample requests

| You want to | Write | Meaning |
|---|---|---|
| Rewrite a text | `Humaniza esse texto: <text>` | Humanize this text |
| Adapt it to a channel | `Humaniza esse post pro LinkedIn: <text>` | Humanize this post for LinkedIn |
| Change the tone | `[FORMAL] Humaniza este e-mail: <text>` | Humanize this e-mail, formal tone |
| Only find out what sounds like AI, with no rewrite | `O que tem de IA neste texto? <text>` | What sounds like AI in this text? |
| See the patterns found and the rewritten text | `[DEBUG] Humaniza: <text>` | Humanize, listing the patterns first |
| Edit a file (Claude Code) | `Humaniza o arquivo docs/post.md` | Humanize the file docs/post.md |

In Claude Code, the file is edited in place. Keep a copy or use Git if you want to compare afterwards.

### If it is not triggered

Call it by name. In Claude Code, type `/humanizer-pt-br:humanizer-pt-br` (plugin) or `/humanizer-pt-br` (manual installation), followed by the text. On claude.ai, write "use the humanizer-pt-br skill" in your request and check that it is enabled in Customize > Skills.

### Control tags

| Tag | Effect |
|---|---|
| `[CASUAL]` | Friendly tone, short sentences, slightly informal |
| `[FORMAL]` | Professional, no opinions or slang |
| `[OPINION]` | Adds a reaction or assessment of facts already in the text, without inventing personal experience |
| `[CANAL: LinkedIn]` | Adapts to the given channel ("canal") |
| `[DEBUG]` | Lists the AI patterns found before the text |
| `[ESTRUTURA]` | Keeps the original structure, without turning lists into prose |
| `[TRAVESSAO: OK]` | Keeps the dashes already in the original, without adding any |

Type the tags exactly as shown. They can be combined. A plain-language request counts as the matching tag ("deixa mais informal", make it more informal, equals `[CASUAL]`).

## Measured results

v3.0.0 benchmark on the holdout set: 68 cases (texts generated by Claude Haiku, Sonnet and Opus, plus hard cases written by hand), 2 rounds, Claude Sonnet as the tested model and Claude Opus as a blind judge. Details in [`evals/`](evals/README.md) and full numbers in [`evals/results/3.0.0/holdout.md`](evals/results/3.0.0/holdout.md) (both in Portuguese).

| | No skill | 2-line prompt | Skill v3.0.0 |
|---|---|---|---|
| Times the judge preferred the alternative over the skill | 9% | 38% | - |
| Replies with a comment before or after the text | 38 of 134 | 0 | 0 |
| Protected spans altered (quote, code, URL, brand) | 6 | 2 | 0 |
| Fidelity errors per reply (judge) | 2.19 | 1.00 | 0.78 |
| Output length relative to the original (median) | 116% | 86% | 74% |
| Average cost per request (US$) | 0.028 | 0.027 | 0.046 |

The skill was triggered on its own in 130 of 136 requests. It costs more because Claude has to load it before replying.

## Upgrading from v2

The plugin, the skill and the marketplace were renamed. In Claude Code:

```
/plugin uninstall humanizer-token-optimizer-pt-br@alexccastilho-skills
/plugin marketplace add alexccastilho/humanizer-pt-br
/plugin install humanizer-pt-br@alexccastilho-humanizer
```

The old marketplace, `alexccastilho-skills`, may be in use by another plugin from the same author; remove it only if it is not. On claude.ai, delete the old skill in Customize > Skills and upload the new ZIP.

## Limits

The skill reduces the marks of AI writing. It does not guarantee a score on any detector and does not promise "undetectable" text. It is also not meant for code, translation, grammar-only correction or removal of watermarks or metadata.

## Repository structure

```
.claude-plugin/
  marketplace.json      catalog for /plugin marketplace add
  plugin.json           plugin manifest
skills/
  humanizer-pt-br/
    SKILL.md            the skill
README.md               documentation in Portuguese
README.en.md            documentation in English
README.es.md            documentation in Spanish
docs/
  ANALISE.md            analysis that led to v2.0.0
evals/                  benchmark, deterministic checker and results per version
tests/                  tests run in CI
scripts/
  build_zip.py          builds the ZIP for claude.ai
```

## Versions

See the [CHANGELOG](CHANGELOG.md) (in Portuguese).

## Author

**Alex Camacho Castilho** ([@alexccastilho](https://github.com/alexccastilho))

## License

[MIT](LICENSE) © 2026 Alex Camacho Castilho

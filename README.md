<p align="center">
  <img src="assets/banner.png" alt="fluff-be-gone: say less, mean more, keep the grammar" width="100%">
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-1a1a1a?style=flat-square" alt="MIT license"></a>
  <img src="https://img.shields.io/badge/version-1.1.2-c8321e?style=flat-square" alt="version 1.1.2">
  <img src="https://img.shields.io/badge/Claude_Code-plugin-5b554b?style=flat-square" alt="Claude Code plugin">
  <img src="https://img.shields.io/badge/Agent_Skill-SKILL.md-2f6b3a?style=flat-square" alt="Agent Skill">
  <a href="https://paypal.me/BEMahdi"><img src="https://img.shields.io/badge/buy_me_a_coffee-PayPal-5b554b?style=flat-square&logo=paypal&logoColor=white" alt="Buy me a coffee"></a>
</p>

<p align="center">
  <b>English</b> · <a href="README.fr.md">Français</a>
</p>

---

You ask a question. Your agent answers *"Great question! I'd be happy to help"*, restates what you said, explains what it's about to do, does it, sums it all up, then asks if you have any other questions.

**fluff-be-gone** keeps the answer and drops the rest.

<p align="center">
  <img src="assets/fluff-demo.gif" alt="Animated demo: filler sentences get struck through and a short answer replaces them, 63% fewer words" width="760">
</p>

## Why not just go caveman?

Telegraphic skills save tokens by dropping articles and writing in fragments. That works, but you end up decoding `Inline obj prop → new ref → re-render` at 2 a.m.

fluff-be-gone cuts **whole useless sentences** instead of grammar. Replies get short and stay easy to read.

|  | Default agent | Caveman style | **fluff-be-gone** |
|---|---|---|---|
| Opening filler & sign-off | yes | no | **no** |
| Full sentences | yes | no | **yes** |
| Answer comes first | sometimes | yes | **yes** |
| Easy for a newcomer to read | yes | not really | **yes** |
| Words in the example below | 60 | not measured | **22** |

## Before / after

<table>
<tr><th>Before</th><th>After (<code>full</code>)</th></tr>
<tr>
<td>

Great question! I'd be happy to help you with that. So, basically, the issue you're seeing is most likely caused by the fact that your environment variable isn't being loaded. Let me explain: Node doesn't read `.env` files automatically. To fix this, you can simply install dotenv. Hope this helps, and let me know if you have any other questions!

</td>
<td>

Node doesn't read `.env` automatically, so `API_KEY` is undefined. Load it at startup:

```js
import 'dotenv/config';
```

Or run `node --env-file=.env app.js` (Node 20.6+).

</td>
</tr>
</table>

<details>
<summary><b>The one rule behind it</b></summary>

<br>

For every sentence, the agent asks itself:

> *If I delete this, does the reader lose a fact, a decision, a warning or a next step?*

If the answer is no, the sentence goes.

</details>

## Install

**Claude Code** (as a plugin):

```text
/plugin marketplace add pixel-noir/fluff-be-gone
/plugin install fluff-be-gone@fluff-be-gone
```

**Claude Code** (manual, personal skill):

```bash
git clone https://github.com/pixel-noir/fluff-be-gone.git
cp -r fluff-be-gone/skills/fluff-be-gone ~/.claude/skills/
```

**Other agents** that load `SKILL.md` files: copy `skills/fluff-be-gone/` into your agent's skills folder.

## Usage

Say `fluff-be-gone`, `no fluff`, `be concise` or `stop the fluff`. In French, `sans blabla`, `droit au but` or `va à l'essentiel` work too.

It stays on for the whole session. To turn it off, say `fluff back`, `normal mode` or `mode normal`.

| Level | What it does |
|---|---|
| `lite` | Drops the openers, closers, flattery and empty offers. Keeps the explanations. |
| `full` | **Default.** Drops all filler, puts the answer first, keeps a one-line *why*. |
| `ultra` | TL;DR. A one-sentence answer first, then 3 lines max for the next step. The *why* only if you ask. |

Switch levels with `fluff-be-gone lite`, `fluff-be-gone full` or `fluff-be-gone ultra`.

> [!IMPORTANT]
> **Some content is never cut, whatever the level:**
> - security warnings and data-loss risks
> - confirmations before irreversible actions
> - code, commands, paths, error messages and versions, exactly as written
> - anything that was not done or not verified
> - numbered steps, in order
> - clarifying questions
> - a full explanation when you're lost or ask *why*

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## Credits

Inspired by [no-fluff](https://github.com/yeaight7/agent-powerups/tree/main/skills/no-fluff) from agent-powerups, which goes the telegraphic way.

## Support

If this project helped you, [buy me a coffee ☕️](https://paypal.me/BEMahdi).

## License

[MIT](LICENSE)

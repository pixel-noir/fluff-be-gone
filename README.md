**English** · [Français](README.fr.md)

---

You ask a question. Your agent answers *"Great question! I'd be happy to help"*, restates what you said, explains what it's about to do, does it, sums it all up, then asks if you have any other questions.

**fluff-be-gone** keeps the answer and drops the rest.

## Why not just go caveman?

Telegraphic skills save tokens by dropping articles and writing in fragments. That works, but you end up decoding `Inline obj prop → new ref → re-render` at 2 a.m.

fluff-be-gone cuts **whole useless sentences** instead of grammar. Replies get short and stay easy to read.

|  | Default agent | Caveman style | **fluff-be-gone** |
|---|---|---|---|
| Opening filler & sign-off | yes | no | **no** |
| Full sentences | yes | no | **yes** |
| Answer comes first | sometimes | yes | **yes** |
| Easy for a newcomer to read | yes | not really | **yes** |
| Words in the example below | 69 | not measured | **28** |

## Before / after

<table>
<tr><th>Before</th><th>After (<code>full</code>)</th></tr>
<tr>
<td>

Great question! I'd be happy to help you with that. So, basically, the issue you're seeing is most likely caused by the fact that your function uses a list as a default value. Let me explain: Python only creates default values once, when the function is defined. To fix this, you can simply use None instead. Hope this helps, and let me know if you have any other questions!

</td>
<td>

Python creates default values once, so every call shares the same list. Default to `None` instead:

```python
def add(item, items=None):
    items = [] if items is None else items
```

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

## Get it

**Claude Code**: this repository is also a plugin marketplace. Add `pixel-noir/fluff-be-gone` from the plugin menu, then enable **fluff-be-gone**. The [Claude Code plugin docs](https://code.claude.com/docs/en/plugins/overview) show how.

**Other agents** that load skill files: copy the `skills/fluff-be-gone` folder into your agent's skills folder.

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

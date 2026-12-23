---
title: Interactive terminal forms with the ask tool
description: "What the omp ask tool can ask through HTML forms and booldeck, and how answers return"
type: note
tags: [ai, agents, omp, forms, ui]
created: 2026-12-22
updated: 2026-12-22
---

# Interactive terminal forms with the ask tool

**Status (2026-12-22): Verified.** Two forms were submitted and their answers returned in an
interactive omp session: one mixed form (text, email, url, date, number, textarea, single select,
multiple select, radio group, checkbox group, context blocks, inline SVG, a `data:` image and a
Mermaid diagram) and one `<booldeck>` with three cards (picture, diagram, context) plus an option
note. Details beyond those two forms come from the upstream documentation quoted below and were
not exercised directly.

## What was learned

An agent can hand the user one HTML `<form>` in the chat; the terminal renders it whole, blocks
until the user submits, and returns the answers to the model as structured JSON. The user answers
with arrow keys, Tab, Space and Enter where the terminal surface supports it; the form is not a
web page and nothing is written to disk by the form itself.

### Controls

| HTML | Answer |
|---|---|
| `<input type="radio">` sharing a name | one value, omitted when none |
| `<input type="checkbox">` sharing a name | array of values |
| lone `<input type="checkbox">` | its `value` when checked, else omitted |
| `<select>` | one value |
| `<select multiple>` | array |
| `text`, `number`, `range`, `date`, `email`, `url`, … | text, or a number when it parses |
| `<textarea>` | text (multi-line) |
| `type="hidden"` | passes through |

- `value`, `checked` and `selected` preselect an answer.
- `required`, `min`/`max`, `minlength`/`maxlength` and `pattern` are enforced on submit; the
  terminal form validates rather than silently accepting bad input. (In the demonstrated form the
  supplied values already satisfied them, so the rejection path was not observed.)
- Every radio group and checkbox group of two or more options whose labels include none called
  "Other…" gets a UI-supplied free-text "Other" answer. A trimmed Other text becomes the radio
  value or is appended to the checkbox array. `<select>` gets no automatic Other.
- One question uses one name; options of a radio or checkbox group share that name.

### Context and embeds

- Prose blocks render text: `<p>`, headings, lists, `<pre>`, `<table>`, `<fieldset>`/`<legend>`.
- `<img src>` renders a picture from an http(s) URL, a `data:` URI, a `file:` URL or a path
  resolved against the session working directory; an image inside a `<label>` contributes only
  its `alt` text.
- Inline `<svg>` renders as a picture.
- `<pre class="mermaid">` (or `<pre><code class="language-mermaid">`) draws a Mermaid diagram,
  rendered as terminal art in the TUI.
- `<script>`, `<style>` and buttons are dropped.

### booldeck

A `<booldeck>` asks rapid-fire yes/no questions, one `<card name>` per card.

- A deck form holds only cards (hidden inputs aside) and nothing else; mixing a deck with other
  named controls is an error. The cards-only rule is why a deck cannot be combined with the
  mixed-form controls above.
- Each card holds content only: pictures, diagrams, text, lists, code, tables. Controls placed
  inside a card are dropped.
- The card's question is its first text block, else its first picture's `alt`, else its name.
- `yes`/`no` attributes relabel both sides of every card, or one card's.
- Answers are `true` for yes and `false` for no; a skipped card is omitted.
- Several decks merge into one; text outside the deck shows above it.
- TUI keys in the swipe deck: `←`/`h`/`n` no, `→`/`l`/`y` yes, `s` skip, `↑`/`k` note,
  `↓`/`j`/`Backspace`/`u` back; `Enter` sends once every card has a verdict.

### Option notes

Pressing `n` (`Alt+N` in a dropdown) on the highlighted option, or `↑` on a deck card, attaches a
free-text note without choosing the option. Notes follow the JSON under `Option notes:` and also
arrive in `details.notes`; an option note carries the option value, or `unchosen: true` when that
option was not chosen. A blank note is removed.

### How answers return

- On submit, the tool result text is `User answers:` followed by the form data as indented JSON
  keyed by control `name` — not Markdown. A deck card's key maps to `true`/`false`.
- A timeout submits the form's current values and marks `details.timedOut`; `ask.timeout` defaults
  to `0` (disabled) and plan mode always disables it.
- `details` also carries `{ answers: { name, question, answer }[], notes? }`, in form order, with
  option labels shown instead of raw values in `answer`.
- User cancellation aborts the turn's tool context; headless sessions cannot use `ask`.
- Pasted images in a text field, Other answer or note are sent as separate image content and
  referenced in the text as `[Image #N, WxH]`.

## Example

The demonstrated mixed form, abridged to one control of each shape:

```html
<form>
  <p>Pick values with ↑/↓ or Tab, Space to toggle, Enter to submit.</p>
  <label>Component name
    <input type="text" name="name" value="demo" pattern="[a-z][a-z0-9-]*" required>
  </label>
  <label>Priority
    <select name="priority">
      <option value="low">low</option>
      <option value="medium" selected>medium</option>
    </select>
  </label>
  <fieldset>
    <legend>Mode (one-of)</legend>
    <label><input type="radio" name="mode" value="draft" checked> Draft</label>
    <label><input type="radio" name="mode" value="publish"> Publish</label>
  </fieldset>
  <fieldset>
    <legend>Checks (many-of)</legend>
    <label><input type="checkbox" name="checks" value="readme" checked> README</label>
    <label><input type="checkbox" name="checks" value="tests"> Tests</label>
  </fieldset>
</form>
```

Of the shape of the demonstrated deck:

```html
<form>
  <booldeck yes="Test" no="Drop">
    <card name="picture_card"><p>A picture and a question.</p></card>
    <card name="diagram_card"><pre class="mermaid">flowchart LR
  card --> answer</pre></card>
  </booldeck>
</form>
```

## Reference

- Upstream tool documentation: <https://github.com/can1357/oh-my-pi/blob/main/docs/tools/ask.md>
- Source entry: `packages/coding-agent/src/tools/ask.ts` in the same repository
- Open interface discussion: <https://github.com/can1357/oh-my-pi/issues/23511> (asked for a
  plain-form option to disable the swipe deck for batch yes/no decisions)

## Portability, scripts and hooks (added 2026-12-22)

- Three demo forms are saved in the config repository at `tools/forms/`
  (`new-component.html`, `all-features.html`, `deck-demo.html`, with a README); each is a
  complete HTML document wrapping one `<form>`, injectable by asking the assistant to render
  the file. Use `data:` URIs or URLs for pictures so a form stays portable; a cwd-relative path
  breaks in another workspace.
- No shell command opens a form directly; headless `omp -p` refuses. RPC hosts receive a
  `form` request carrying the HTML (Python `omp-rpc` SDK README), ACP turns the form into an
  elicitation, and extension UIs without form support walk the fields one by one via
  `select`/`input`/`editor`.
- Hooks can consume answers in `tool_result` (`event.details.answers/notes`) and inspect,
  rewrite (`input.html`) or block the call in `tool_call`; their UI context has
  `select`/`confirm`/`input`/`editor`/`custom` but not the HTML form dialog. Triggering an HTML
  ask from a hook is indirect (injected message or a slash command asking the model to call
  `ask`).
- Other harnesses checked on 2026-12-22 use structured question tools instead of arbitrary
  HTML: Claude Code `AskUserQuestion` (`questions[]`, `options`, `multiSelect`, option previews
  with `previewFormat: 'html'|'markdown'`), OpenCode `question`, Gemini CLI `ask_user`, Codex
  `request_user_input`; MCP elicitation is JSON-schema based. The sibling `z80dev/lemon` has
  the same `ask`-with-`html` design. Chrome WebMCP exposes standard HTML forms to agents as
  tools — the opposite direction. Full context: [oh-my-pi notes](oh-my-pi.md).

## Where to resume

- Whether the feature is widely known: it ships in the public oh-my-pi repository and has open
  issues, so it is discussed — the repository and issue tracker are where to look, not general
  tech press. No evidence of wider coverage was gathered on 2026-12-22.
- Next useful test, if ever needed: a form rejected on submit by `required`/`pattern`, and the
  timeout path with a non-zero `ask.timeout`.

# Review UI

Generate one new DOM visualization for this diff. Use it for the inline view and the full review’s Overview. Derive the layout, labels, inputs and outputs from the observed behavior. For example, show timing on a timeline, precedence in a live preview, failure paths in a matrix, or spacing at scale. These are examples. The layout is free-form.

Use controls for inputs that change a demonstrated outcome. A range input represents a meaningful numeric dimension with units. For fixed relationships draw the diagram directly. Label assumptions and distinguish attempts from confirmed results. Cite the findings behind each outcome with `cite("R1")`.

## Display data

`display.json` contains the following fields.

- `initial` and the completed ELI5 `result`. Append each follow-up with a new reference as `{ref,fact}` to the display copy of `initial.findings`. Each `result.requested[].item` is a one-based index into `initial.requested`.
- `topics` maps each reference to a short behavior heading in the review language. Use the same heading for related findings, e.g. `{"R1":"Retry timing","R2":"Retry timing","R3":"Offline delivery"}`. Explanation groups changes, requirements, decisions and extras by that heading. Each row keeps its own citation.
- `lang` is the language of the review (`it` or `en` for built-in labels).
- `refs` maps each reference to `{side,path,line}`. Side `F` selects the head and `B` the merge base. Paths are repository-relative and lines start at 1.
- For pull requests, `pr` contains `url`, `title`, `head` and `mergeBase`. The latter two are full commit SHAs.

## Drawing

Write `view.js` as a JavaScript function body. Append the visualization to `root` synchronously. The surrounding UI already displays the summary, Explanation, sources and draft.

- `el(tag, className, ...children)` creates a DOM element with nodes or text. `cite(ref)` returns a source button. `result`, `findings` and `topics` supply data. Render data as text nodes.
- Use native DOM, SVG, event listeners and element style properties. Responsive helpers include `ev-row`, `ev-stack`, `ev-grid`, `ev-panel`, `ev-muted` and `ev-button` with `aria-pressed`. Theme colors include `var(--ink)`, `--sub`, `--line`, `--soft`, `--paper`, `--rust` and `--good`.
- `state` holds restored control values. On input, update the affected nodes and call `save({…})` with the current values.

## Assembly

Use the following Python 3 snippet with the skill directory as argument from the output directory. It embeds the same drawing in [inline.html](inline.html) and [review.html](review.html).

```python
import base64, hashlib, json, sys
from pathlib import Path
skill = Path(sys.argv[1])
data = json.loads(Path("display.json").read_text(encoding="utf-8"))
body = Path("view.js").read_text(encoding="utf-8").replace("</", "<\\/")
draw = 'document.getElementById("eli5-review").draw(({root,el,cite,state,save,result,findings,topics})=>{\n' + body + '\n});'
b64 = lambda b: base64.b64encode(b).decode("ascii")
digest = b64(hashlib.sha256(draw.encode()).digest())
for name in ("inline.html", "review.html"):
    fields = data if name == "review.html" else {k: data[k] for k in ("initial","result","topics","lang")}
    payload = b64(json.dumps(fields, ensure_ascii=False, separators=(",",":")).encode())
    html = (skill / name).read_text(encoding="utf-8")
    html = html.replace("ELI5_REVIEW_BASE64", payload).replace("ELI5_VIEW_HASH", digest)
    Path(name).write_text(html.replace("/*ELI5_VIEW_JS*/", draw), encoding="utf-8")
```

Call `eli5.draw({id, view, topics})` with the review's `id`, the text of `view.js` unchanged (up to 24,000 characters) and the `topics` map. The review's page on eli5bot.com then shows this drawing. Calling it again replaces it.

Render the inline fragment with the host's visualization tool when available: Visualize in Codex, and in Claude the widget tool (`show_widget`), passing the assembled `inline.html` unchanged. Link the standalone `review.html` and the review's `url` in the reply. Claude Code Desktop opens it in the Browser pane. Terminal output includes a summary and the local link.

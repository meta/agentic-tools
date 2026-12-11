# report.html

Build `report.html` from `assets/report.html` and `audit.json`. The result is
one self-contained file with no external assets or scripts.

1. Fill the template in memory or in the reserved owner-only temporary file.
2. Replace every upper-case token with its value from the Tokens table.
3. Fill the row snippets and insert them at their `<!--SECTION-->` markers.
4. Remove the regions this file says to remove, from `<!--SECTION:START-->`
   through `<!--SECTION:END-->`.
5. Delete every remaining `<!--…-->` marker and check that no `{{` is left.
6. Publish both files through the [safe output workflow](output.md#publish-output-files-safely).

**Escape inserted text once:** `&` as `&amp;`, `<` as `&lt;`, `>` as `&gt;`,
`"` as `&quot;`, `'` as `&#x27;`, `{` as `&#123;` and `}` as `&#125;`. Use only
the values listed in `output.md` in CSS classes.

In the row snippets, a lower-case `{{field}}` is that field of the item.

## Order

- **Findings:** Critical, then Warning, then Info. Keep the `audit.json` order
  within a severity. Number them from 1 in this order.
- **Suggestions:** the `audit.json` order.
- **Checklist:** high, then medium, then low.

## Tokens

| Token | Value |
|---|---|
| `{{TITLE}}` | `Mobile App Signals Audit — <last part of coverage.project> — <VERDICT_HEAD>` |
| `{{PROJECT}}`, `{{TARGET}}`, `{{PLATFORM}}`, `{{ANALYSIS_MODE}}`, `{{GENERATED}}`, `{{VERSION}}`, `{{VERSION_STATE}}`, `{{SOURCE}}` | The `coverage` field named by the token in lower case, such as `coverage.project` |
| `{{SDK}}` | `AppsFlyer`, `Adjust`, `coverage.sdk_name` for `other`, or `No SDK` for `unknown` |
| `{{LANGUAGE}}` | `Kotlin`, `Java`, `Kotlin/Java`, `Swift`, `Objective-C`, `Swift/Objective-C`, `JavaScript`, `TypeScript`, `Dart`, `C#`, or `source` for `unknown` |
| `{{VERDICT_TONE}}`, `{{VERDICT_HEAD}}` | From the verdict table |
| `{{VERDICT_SUB}}` | The non-zero severity counts, such as `1 Critical · 2 Warning`, or `No findings from the checks that ran`. For `no-sdk`: `No MMP SDK found`. |
| `{{N_CRITICAL}}`, `{{N_WARNING}}`, `{{N_INFO}}` | Finding counts by severity |
| `{{N_FINDINGS}}`, `{{N_EVENTS}}` | The number of findings and events |

Replace every occurrence of a token.

## Verdict

Use the first row that matches.

| When | Tone | Head |
|---|---|---|
| `status` is `no-sdk` | `ok` | No SDK |
| Any Critical finding | `crit` | Action required |
| Any Warning finding | `warn` | Review recommended |
| Any Info finding, or any high-priority suggestion or checklist item | `info` | Check the items below |
| Otherwise | `ok` | Clean |

## No SDK

Remove the `DO-FIRST`, `FINDINGS`, `EVENTS`, `SUGGESTIONS` and `CHECKLIST`
regions. Insert at `<!--NO-SDK-->`:

```html
<div class="clean"><b>No MMP SDK found.</b>See Coverage for what was inspected.</div>
```

In an audit with an SDK, insert nothing at `<!--NO-SDK-->`.

## Do first

Up to three items, in this order: Critical findings, then Warning findings,
verified before heuristic within each; high-priority suggestions;
high-priority checklist items. Link a finding to `#f<n>`, a suggestion to
`#s<n>`, and a checklist item to `#checklist`. Insert at `<!--DO-FIRST-->`:

```html
<li><a href="#f1">{{finding title, suggestion title or checklist text}}</a></li>
```

With no items, remove the `DO-FIRST` region.

## Findings

`<n>` is the finding's number, `<nn>` the same with two digits (`01`) and `<i>`
the number minus one. Leave out the evidence lines when there's no `evidence`,
and the `Also at` line when there's no `also_at`; give each `also_at` place its
own `<code>`.

```html
<article class="entry sev-{{severity}}" id="f<n>" style="--i:<i>">
  <div class="entry__no"><nn></div>
  <div class="entry__main">
    <div class="entry__head">
      <h3 class="entry__id">{{title}}</h3>
      <div class="tags"><span class="tag tag--sev sev-{{severity}}">{{severity}}</span><span class="tag">{{id}}</span><span class="tag">{{check}}</span><span class="tag tag--{{verifiability}}">{{verifiability}}</span></div>
    </div>
    <p class="loc"><span class="lbl">Evidence</span><code>{{evidence.file}}:{{evidence.line}}</code></p>
    <pre class="snip">{{evidence.snippet}}</pre>
    <p class="loc"><span class="lbl">Also at</span><code>{{file}}:{{line}}</code></p>
    <p class="msg">{{message}}</p>
    <div class="rec"><span class="rec__label">Fix</span><p class="rec__body">{{remediation}}</p></div>
  </div>
</article>
```

Insert at `<!--FINDINGS-->`. With no findings, insert:

```html
<div class="clean"><b>No findings from the checks that ran.</b>See Coverage for what was inspected.</div>
```

## Events

Standard event rows first. After them, put the custom event rows inside
`<details class="custom"><summary><count> custom events</summary>…</details>`,
or leave it out when there are no custom events.
Give each parameter key its own `<span class="pkey">`. With no keys, use one
`<span class="pnote">` by `params_state`: `empty` "No parameters.",
`unresolved` "Parameters could not be resolved from the code.", `auto`
"Parameters are set automatically by the SDK."

```html
<article class="ev">
  <div class="ev__head"><h3 class="ev__name">{{name}}</h3><span class="tag tag--src">{{source}}</span><span class="tag tag--{{kind}}">{{kind}}</span></div>
  <dl class="ev__meta"><dt>Trigger</dt><dd>{{trigger}} <code>{{file}}:{{line}}</code></dd><dt>Parameters</dt><dd><span class="pkey">{{param}}</span></dd></dl>
</article>
```

Insert at `<!--EVENTS-->`. With no events, insert:

```html
<div class="clean"><b>No events sent to the MMP were found.</b>See the suggestions for events to add.</div>
```

## Suggestions

Number them as for findings. `<Priority>` is `High`, `Medium` or `Low`. Leave
out the Meta event tag, the parameters line and the code block when the
suggestion has no `meta_event`.

```html
<article class="sug pri-{{priority}}" id="s<n>" style="--i:<i>">
  <div class="sug__no"><nn></div>
  <div class="sug__main">
    <div class="sug__head"><h3 class="sug__id">{{title}}</h3><div class="tags"><span class="tag tag--pri pri-{{priority}}"><Priority></span><span class="tag tag--standard">Meta {{meta_event}}</span><span class="tag">effort: {{effort}}</span></div></div>
    <p class="loc"><span class="lbl">Where</span><code>{{location}}</code></p>
    <p class="msg">{{rationale}}</p>
    <p class="loc"><span class="lbl">Parameters</span><span class="pkey">{{param}}</span></p>
    <pre class="snip">{{code}}</pre>
    <div class="rec"><span class="rec__label">Action</span><p class="rec__body">{{action}}</p></div>
  </div>
</article>
```

Insert at `<!--SUGGESTIONS-->`. With none, remove the `SUGGESTIONS` region.

## Checklist

```html
<li><span class="box"></span><span>{{text}}</span><span class="tags"><span class="tag tag--pri pri-{{priority}}">{{priority}}</span><span class="tag">{{where}}</span></span></li>
```

Insert at `<!--CHECKLIST-->`. With none, remove the `CHECKLIST` region.

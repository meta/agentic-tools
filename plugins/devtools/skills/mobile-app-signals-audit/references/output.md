# audit.json

Assemble one JSON object in this shape, then check it against "Self-check"
below. Serialize it with Python 3's JSON library; never build JSON through string
interpolation or template replacement.

```json
{
  "schema_version": 3,
  "status": "ok",
  "coverage": {
    "project": "<path audited>",
    "target": ":app",
    "mode": "dedicated",
    "sdk_family": "appsflyer",
    "sdk_name": "com.appsflyer:af-android-sdk",
    "platform": "android",
    "language": "kotlin",
    "version": "6.17.3",
    "version_state": "resolved",
    "source": "gradle/libs.versions.toml:12",
    "analysis_mode": "static source review; release; Google Play",
    "generated": "2026-11-06T10:00:00Z"
  },
  "findings": [],
  "events": [],
  "suggestions": [],
  "manual_checklist": []
}
```

## Coverage

| Field | Values |
|---|---|
| `status` | `ok`, or `no-sdk` when no MMP SDK was found |
| `project` | The project path as the user gave it |
| `target` | The app target audited, for example `:app` or an Xcode target name |
| `mode` | `dedicated` with an MMP file, `generic` with `generic.md` or when no SDK is found |
| `sdk_family` | `appsflyer` or `adjust`, also through a plugin; `other` for any other MMP; `unknown` when no SDK is found |
| `sdk_name` | The SDK or plugin as the project declares it, such as `com.appsflyer:af-android-sdk`, or `none` |
| `platform` | `android`, `ios`, `react-native`, `flutter` or `unity` |
| `language` | `kotlin`, `java`, `kotlin-java`, `swift`, `objc`, `swift-objc`, `javascript`, `typescript`, `dart`, `csharp`, or `unknown` |
| `version` | The version that ships, or `unknown`. Never a range such as `6.+`. |
| `version_state` | `resolved`, `unresolved`, or `absent` (no SDK) |
| `source` | Where the SDK version is set, as `file:line`, or `unknown` |
| `analysis_mode` | `static source review`, then the variant and the store you assumed |
| `generated` | The time you wrote the file, in ISO 8601 |

## Masking

Mask credential-shaped values before they enter `audit.json`, HTML, terminal
output or error text. This includes developer and API keys, app tokens, access
and refresh tokens, purchase tokens, order and user identifiers, passwords,
secrets, authorization headers and values with credential-bearing names.
Replace the complete value with `[REDACTED]`; do not retain a prefix or suffix.
A snippet stays the real line of code with only those values masked.

Don't mask public IDs: Adjust event tokens, the Meta App ID, store app IDs and
ad unit IDs. Apply the masking rule to every dedicated and generic route and to
all free-text fields.

## Findings

| Field | Values |
|---|---|
| `id` | The rubric rule, for example `value-major-units`, or `OTHER` |
| `check` | The check named in that rule's section heading |
| `title` | What is wrong, in a few words |
| `severity` | `Critical`, `Warning`, or `Info`, as the rule says |
| `verifiability` | `verified` or `heuristic`, as the rule says |
| `message` | What is wrong and why it matters for Meta, in one or two sentences |
| `remediation` | The fix |
| `evidence` | `{"file", "line", "snippet"}`, with a numeric `line`. Omit it for something missing project-wide. |
| `also_at` | Optional. Other places with the same problem, as `[{"file", "line"}]`. |

## Events

List each event that running code sends to the MMP. Put events from unused
helpers in the checklist, not here. Don't list an event that is built but never
sent.

| Field | Values |
|---|---|
| `name` | Event name as sent. Write parts set at runtime as `<placeholder>`, for example `level_<n>_done`. |
| `source` | The SDK call, such as `logEvent` |
| `file`, `line` | Where the event is sent, or where it is defined when a wrapper sends it |
| `trigger` | The enclosing method, or `<Event> via <Wrapper>.<method>` |
| `kind` | `standard` for the MMP's predefined event names, otherwise `custom` |
| `params_state` | `resolved` (`params` lists them), `empty` (no parameters), `unresolved`, or `auto` (set by the SDK) |
| `params` | Parameter keys, as sent |

## Suggestions

Up to ten, highest priority first.

| Field | Values |
|---|---|
| `title` | The suggestion, in a few words |
| `priority` | `high`, `medium` or `low` |
| `rationale` | Why it helps Meta measurement |
| `action` | What to do |
| `location` | `file:line` where to act, or `dashboard` |
| `effort` | `low`, `medium` or `high` |

A recommended event (rubric `recommended-events`) also has all three of:
- `meta_event`: a Meta event from the `recommended-events` table, for example
  `CompleteRegistration`;
- `params`: the parameter keys to send, as the MMP file names them;
- `code`: one line to add at `location`, in the app's language.

## Checklist

`manual_checklist` lists what the user must confirm by hand: the rubric's
"Verify outside code" items that apply, plus anything unresolved. Leave out
items that passed or don't apply. Each item is:

| Field | Values |
|---|---|
| `text` | What to confirm, with its location when there is one |
| `priority` | `high` if it can stop installs or purchases reaching Meta, otherwise `medium` or `low` |
| `where` | `code`, `dashboard` or `device` |

## No SDK found

Set `status` to `no-sdk`, `mode` to `generic`, `sdk_name` to `none`,
`sdk_family` and `version` to `unknown`, `version_state` to `absent`, and every
array to empty.

## Publish output files safely

For every route that produces files, assemble the intended `audit.json` and
`report.html` bytes before touching either destination. Use Python 3
standard-library file APIs; never run project-controlled commands or scripts.

1. Canonicalize the requested output directory. Create it with owner-only
   permissions when missing, then `lstat` it. Reject a symlink, non-directory or
   resolved path other than the selected output directory.
2. Use only the basenames `audit.json` and `report.html`. `lstat` each
   destination. A missing destination is allowed; an existing destination must
   be a regular non-symlink file.
3. Validate the complete bytes before publication. Parse `audit.json` with a
   JSON parser and require integer `schema_version=3`. For HTML, require every
   authored token and insertion marker to be consumed while preserving the CSP
   meta tag.
4. Create an owner-only temporary regular file in the same output directory
   with exclusive-create and no-follow semantics. Write the intended bytes,
   flush and close it, then atomically replace the missing or validated regular
   destination. Never open a published destination directly for truncating
   writes.
5. Reopen the published file with the same no-follow and containment checks and
   verify its bytes exactly match the intended output. Report completion only
   after both files pass verification.

On temporary-file creation, write, validation, atomic-replace or verification
failure, remove any owned temporary file, stop and report the exact path and
operating-system error. Do not fall back to a direct or truncating write.

## Self-check

- Every field in the tables above is present and non-empty, except optional
  ones. `line` values are positive integers.
- Each finding's `id` is a rubric rule that is a finding, not one marked "Not a
  finding". Its `check`, `severity` and `verifiability` are ones that rule
  allows.
- No two findings share the same `id`, evidence file and line.
- `version` is one version or `unknown`, never a range. A `resolved` version
  isn't `unknown`. With `status` `ok`, `sdk_family` isn't `unknown` and
  `version_state` isn't `absent`. `sdk_family` `other` goes with `mode`
  `generic`.
- An event with `params_state` `resolved` lists its parameters; one with
  `empty` lists none.
- At most ten suggestions. A suggestion has all of `meta_event`, `params` and
  `code`, or none of them, and `meta_event` is in the `recommended-events`
  table.
- Every value in the "Values" columns is one listed there.
- Every cited file and line exists in the project.
- Secrets are masked (see Masking).

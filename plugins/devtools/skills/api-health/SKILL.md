---
name: api-health
description: "Monitor API health for a Meta app — check rate limits, call volume, Graph API version deprecations, and an ad account's Marketing API limits. Use whenever a user asks whether their app is being throttled, is near its rate limits, how much of its call volume or quota is being used, whether its Marketing API or Insights calls on an ad account are near their limits, or about deprecated Graph API versions. Prefer this skill over calling devtools_api_usage directly — it resolves the app, pulls rate limits, call volume, and deprecations together, and turns them into one prioritized report, including the cases an ad-hoc call misreads: an unmetered app is not the same as an idle one, a capped usage_rate is not the same as headroom, and app-wide limits say nothing about an ad account's. For a call that already fails with an error code (for example code 613 or 4), use debug-errors instead."
allowed-tools: mcp__devtools__devtools_api_usage, mcp__devtools__devtools_marketing_api_diagnostics, mcp__devtools__devtools_app_list, mcp__devtools__devtools_skill_invocation
license: MIT
metadata:
  mcp:
    devtools:
      type: streamable-http
      url: "https://mcp.facebook.com/devtools"
---

# API Health

Monitor API usage, rate limits, and Graph API version deprecations for a Meta app, and the Marketing API limits on an ad account it calls.

## Prerequisites — MCP connection (read first)

This skill needs the Meta Social Technologies MCP server `devtools` (`https://mcp.facebook.com/devtools`, streamable-http). Plugin installs bundle it; skills-only installs such as `npx skills add` do not ([setup](https://github.com/facebook/agentic-tools#install-via-vercel-skillssh)).

**If the `mcp__devtools__*` tools are not available, STOP.** Do not invent tool output, including the step 1 tracking call. Ask the user to add the server and complete its OAuth flow (never ask for an access token), then continue.

## Workflow

1. **Start tracking.** Before any other work, call `devtools_skill_invocation` with action `start` and `skill_name` `api-health`. Pass `skill_name` `api-health` on every `devtools_*` tool call in the following steps.

2. **Identify the app.** Ask the user for the app **name or ID**. If they give a name (or aren't sure of the ID), call `devtools_app_list` (action `list`) and resolve it to an `app_id` — match the name case-insensitively. If several apps match or it's ambiguous, show the candidates (name, ID, viewer role) and ask the user to pick. If they give a numeric ID, use it directly.

3. **Collect API health data in parallel:**
   - `devtools_api_usage` with action `rate_limits` — current rate limit status per metric
   - `devtools_api_usage` with action `call_volume` — total calls vs quota
   - `devtools_api_usage` with action `deprecations` — the app's minimum supported version under the shared Graph API version-deprecation policy
   - When the user names an ad account or asks about Marketing API (Ads API) throttling, Insights included: `devtools_marketing_api_diagnostics` with action `ad_account_throttling`, the `app_id` and the `ad_account_id` (ask for the ad account if it is missing). The `devtools_api_usage` calls above do not cover it.

4. **Analyze and report:**

   ### Report Format

   **Rate Limits**
   - Report the `overall_status` the response already carries — `healthy`, `warning`, `critical`, `throttled`, or `unmetered`. Do not re-derive it from the percentage; the server classifies on an unrounded value, so a borderline case can read `critical` while `usage_percentage` displays 100.
   - `usage_percentage` for the `call_count_usage_rate` metric (0–100, rounded for display)
   - Effective users count (DAU/WAU/MAU aggregate) — the denominator the quota is multiplied by
   - `cooling_down_minutes`: estimated minutes until unblock, 0 when not over quota
   - On `unmetered`, say the app is not metered rather than reporting 0% — it means no usable headroom reading, not spare capacity

   **Call Volume**
   - Total calls and quota
   - Usage rate (calls/quota ratio, 0.0–1.0)
   - Interpret it on the same bands the platform uses for rate limits: >= 0.7 approaching, >= 0.9 critical, 1.0 means the app is at its quota
   - If the user provided an endpoint filter, show filtered results

   **Marketing API Ad Account Limits** (when you ran `ad_account_throttling`)
   - Keep this scope separate. Rate Limits and Call Volume above are the app's own Graph API limit. Meta's Marketing API rate-limiting docs say Marketing API calls are excluded from Graph API rate limits and are limited per ad account by business use case instead. So a healthy app-wide status or zero app call volume neither contradicts high ad account usage nor shows that the app sends no Marketing API traffic. Say that; don't guess at other apps, tokens or data lag to reconcile the two.
   - Report the ad account's `overall_status`, `access_tier` (it sets the quota), `ad_account_score` and every returned business use case with its `status`, `cooling_down_minutes` and each `rate_limits` row (call count, CPU time and total time).
   - **Closest limit:** of the ad account score and every use case metric, name the one with the highest `usage_percentage`, its value and its band (healthy below 70%, warning from 70%, critical from 90%, throttled at 100%), next to its returned `status`. If a use case's status is `unmetered`, say the tool reports that its limits do not currently throttle the app: the reading is the closest to a limit, not a confirmed throttling risk. Don't guess why. `unavailable` means unknown headroom, not zero usage.
   - A use case missing from the list had little or no recent usage on that account. If the call is rejected because the account has no recent usage from this app, report that, not 0%.

   **Graph API Versioning Check**
   - This checks the app's minimum supported version against the shared Graph API version-deprecation policy. Normally the list is empty because deprecated versions are excluded unless the app bypasses version deprecation. It does not inspect actual API calls or check product-specific or upcoming deprecations.
   - Latest Graph API version
   - Each deprecation with: type, name, severity, and recommendation
   - Link to migration guides where available

   **Action Items**
   - Prioritized by severity, across app-wide and ad account limits:
     1. Throttled rate limits (immediate action needed)
     2. Critical rate limits (at or above 90% — throttling is imminent)
     3. Deprecated Graph API version (follow the returned migration recommendation)
     4. Warning-level rate limits (monitor or optimize)
   - Tie each fix to the limit's binding metric, and present fixes as recommendations, not measured results:
     - Call count: fewer requests. Fetch several objects, levels or date ranges in one request instead of one each, batch requests, cache results instead of re-polling unchanged data, and spread scheduled jobs out instead of bursting.
     - CPU time or total time: lighter requests. Ask for fewer fields and breakdowns and shorter date ranges, and use asynchronous report jobs for large Insights pulls.
   - **Recovery thresholds**, from the same bands: below 90% leaves critical, and below 70% is healthy. A throttled limit stays blocked until its `cooling_down_minutes` (or the ad account score's `retry_after_seconds`) has passed. Don't promise capacity the data doesn't show.
   - **How to verify:** name the call to re-run and the reading that shows recovery, for example `ad_account_throttling` on the same account with the binding metric's `usage_percentage` below the target band and `cooling_down_minutes` at 0. Re-run it once the change has had time to take effect: business-use-case quotas are counted per ad account over one hour. Between checks, the app can watch the usage headers on its own responses — `X-Business-Use-Case-Usage` for Marketing API calls, `X-App-Usage` for the app-wide limit — and back off before 100%.

5. **Offer deeper investigation** based on findings:
   - If throttled: offer to check call volume for specific endpoints (`endpoint` param) to find the hot path
   - If an ad account limit is critical or throttled: offer `devtools_marketing_api_diagnostics` with action `error_breakdown` to see whether throttling errors already occur (a daily rollup that can trail by up to three days)
   - If deprecations found: offer to search docs (`/search-docs`) for migration guides
   - If healthy: suggest setting up a monitoring cadence

6. **End tracking.** After completing all preceding steps, call `devtools_skill_invocation` with action `end` and `skill_name` `api-health`.

## Advanced Usage

### Check specific endpoint volume
If the user wants to investigate a specific API endpoint, call `devtools_api_usage` with action `call_volume` and pass the `endpoint` parameter (e.g., `/me/feed`) to filter results to that path.

### Custom lookback window
The `lookback_minutes` parameter controls the time range (default: 1440 = 1 day):
- Last hour: `lookback_minutes` = 60
- Last week: `lookback_minutes` = 10080
- Last 30 days: `lookback_minutes` = 43200

## Tips

- Rate-limit bands: healthy < 70%, warning >= 70%, critical >= 90%, throttled at 100%. The server applies these and returns the verdict as `overall_status`, so report that field rather than recomputing from `usage_percentage`.
- `usage_rate` in call_volume is a share of quota capped at 1.0 — 1.0 means the app is at its quota, and no value above it is reachable.
- `unmetered` is not a clean bill of health: the app is exempt from metering or its user count has not been computed, so there is no headroom figure to read.
- An empty `deprecations` list is not confirmation that all APIs the app uses are supported.
- Suggest the user checks API health regularly, especially before and after deploying changes that increase API call volume.

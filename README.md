# VITAJU DueGuard — public product preview

**Status: documentation and static examples only.** No publicly callable API, subscription, API key, purchase, or live service is available from this repository. The illustrative API host deliberately cannot resolve.

## Stop avoidable deadline discrepancies

DueGuard is a deadline-review API concept for finance, procurement, ERP integrations and cross-border operations. Given an explicitly specified scheduling rule, the locally tested prototype calculates business or calendar days, accounts for selected holiday calendars, resolves local cutoffs to UTC, and flags disagreement with a recorded date.

- Explicit start-day inclusion, counting basis and holiday roll rules.
- Compare recorded and calculated deadlines before human review.
- Multi-calendar civil dates: count only days open in every selected calendar.
- Explain the result with the holiday calendar's scope, source and version.
- Refuse unknown, unsupported, stale or ambiguous inputs instead of silently guessing.

These describe tested local prototype capabilities, not a public service guarantee or a claim that every real contract is covered.

## Example: a delivery deadline

A synthetic delivery starts March 25, 2027. Count one business day, excluding the start date, using England and Wales published bank holidays. Set the cutoff to 17:00 Europe/London.

March 26 and 29 are published bank holidays; March 27–28 are a weekend. The result is March 30, 17:00 local (16:00 UTC after the March 28 clock change). A recorded March 29 deadline is therefore flagged MISMATCH under the explicitly supplied rule.

See [sample request](request.json), [sample response excerpt](response.json), and [illustrative API contract](openapi.json). These samples are literal static files derived from a local prototype run in December 2026; the response is intentionally abbreviated. It is not a live calculation, current calendar feed, legal judgment or payment approval.

Official sources: [England and Wales bank holidays](https://www.gov.uk/bank-holidays) and [UK clock changes](https://www.gov.uk/when-do-the-clocks-change).

## Scope and limitations

The dated local prototype snapshot covers 2026–2027 only: Taiwan government administrative office days; England and Wales published bank holidays (not Scotland or Northern Ireland); US federal employee holidays; Japan national holidays; Singapore public holidays using standard Sunday-rest substitutes. User-supplied custom schedules are not independently verified. Unsupported regions or periods must not be inferred. This is not a bank settlement calendar or an employers' closure calendar. A multi-calendar civil date is not an overlap of business hours.

A deadline depends on the applicable contract, law, organization and actual operating schedules. DueGuard does not interpret legal obligations, certify statutory deadlines, initiate payment, confirm bank settlement, or replace human review. Data freshness and time-zone ambiguity must be checked at use time. This preview does not establish live reliability, SLA, customer adoption, pricing or commercial availability.

## Feedback

If public repository issues are enabled, use synthetic dates and generic use cases only to suggest improvements. Do not post real contracts, names, customer records, account numbers, payment amounts, credentials, access tokens, or internal documents. Do not submit security-sensitive details through public issues. No support-response commitment is made during preview.

See [NOTICE](NOTICE.md) for scope and rights information.

## VITAJU product catalogue and current feedback

- [Explore all twelve VITAJU Guard previews](https://github.com/VITAJU-Nick/VITAJU-Nick#vitaju--guard-series).
- [Read the existing synthetic example](request.json). This is a documentation illustration, not a live API or customer result.
- [Share workflow feedback or documentation issues](https://github.com/VITAJU-Nick/dueguard-preview/issues). This is the current GitHub feedback route, superseding any earlier proposed or conditional route above.

Feedback is voluntary: tell us what workflow you would want to review and what outcome would help. Use invented examples only; never share customer records, private configurations, credentials or personal information.

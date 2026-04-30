# Purple Team: Scoring / "Risk Ratings"

The report template is the source of truth, this page may be outdated.

A client may ask for custom scoring, we're not hard and fast on this framework, but reporting may be more difficult considering our reporting tooling is bound to this framework.

Purple Team test cases are unique. The scoring methodology cannot easily be shared, nor does it translate readily to other scoring approaches, such as STA's. Thus, we have devised our own scoring system which we are open to feedback on as there is no industry standard framework for this type of work.

We score each testcase on the following axes:

- Prevention maturity - considers auto-containment, application control etc.
- Detection maturity - considers host/network visibility, logging, alerting etc.
- Priority - considers the risk of the testcase against the ease of implementation i.e "bang for buck" return on investment rather than sheer STA-esque "risk"

A 4+ should be seldom used, unless it's truly blown your socks off, it's not a 4+ :wink:

## Prevention

![](8309dc3e15be3343e07247a57304c754922a459e2e3715216270ee97daed1a4d)

## Detection

## Priority

"Improvement" is not quantifiable and is highly contextual so it's a complete finger lick in the air ¯\\_(ツ)\_/¯

![](47ce58c2991eec595e682e35edb530b4e91881cde19564378bc580ada1d31fc9)

## Technical Findings

If we notice critical STA findings, we'll add them (Appendix B) for the client to investigate. We intentionally do not add risk ratings to these as they are merely observations we did not explore, and we also don't want the client to focus on them. The meat of the report is their detection and response. If there are questions that fall out of the STA-y findings, try to accommodate them at a very high level, but for anything more, point them towards an INPT.
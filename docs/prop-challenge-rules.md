# Prop challenge rule sets

The simulated prop challenges (accounts widget → challenges) check trades against versioned rule sets.
The values live in one place in `index.html`: `PROP_RULESETS` and `PROP_RULE_SOURCES` in the
"Prop-firm challenge simulator" script. Each challenge stores the rule set `id`, `version` and check date it
was created with (`challenge.ruleset`), so later rule edits never change an existing challenge.
To update a firm's rules, add a new version rather than editing values in place.

All sources were checked on **2026-12-03**. Only end-of-day drawdown products are included
(Apex intraday/legacy and LucidDaily are left out on purpose).

| Rule set | Version | Sources |
|---|---|---|
| `topstep-combine` (Trading Combine → Express Funded Account) | 2026-12 | [Combine parameters](https://help.topstep.com/en/articles/8284197-trading-combine-parameters) · [Consistency](https://help.topstep.com/en/articles/8284208-consistency-at-topstep) · [XFA parameters](https://help.topstep.com/en/articles/8284215-express-funded-account-parameters) · [Maximum Loss Limit](https://help.topstep.com/en/articles/8284204-what-is-the-maximum-loss-limit) · [Payout policy](https://help.topstep.com/en/articles/8284233-topstep-payout-policy) |
| `lucid-flex` (LucidFlex) | 2026-12 | [Evaluation](https://support.lucidtrading.com/en/articles/12945790-lucidflex-evaluation-account) · [Consistency](https://support.lucidtrading.com/en/articles/12945805-lucidflex-consistency-percentage) · [Drawdown](https://support.lucidtrading.com/en/articles/12945815-lucidflex-drawdown) · [Funded](https://support.lucidtrading.com/en/articles/12945795-lucidflex-funded-account) · [Payouts](https://support.lucidtrading.com/en/articles/12945796-lucidflex-payouts) · [Customization](https://support.lucidtrading.com/en/articles/16226050-lucidflex-customization) · [100K product page (DLL)](https://lucidtrading.com/product/lucidflex-100k/) |
| `lucid-pro` (LucidPro) | 2026-12 | [Evaluation](https://support.lucidtrading.com/en/articles/12890029-lucidpro-evaluation-account) · [Drawdown](https://support.lucidtrading.com/en/articles/12890136-lucidpro-drawdown) · [Daily loss limit](https://support.lucidtrading.com/en/articles/12890122-lucidpro-daily-loss-limit) · [Funded](https://support.lucidtrading.com/en/articles/12890069-lucidpro-funded-account) · [Payouts](https://support.lucidtrading.com/en/articles/12890092-lucidpro-payouts) · [Consistency](https://support.lucidtrading.com/en/articles/12890109-lucidpro-consistency-percentage) · [Customization](https://support.lucidtrading.com/en/articles/16226068-lucidpro-customization) |
| `apex-eod` (EOD Evaluation → EOD Performance Account) | 2026-12 | [EOD evaluations](https://apextraderfunding.com/help-center/eod-trailing-drawdown-accounts/eod-evaluations/) · [EOD drawdown](https://apextraderfunding.com/help-center/eod-trailing-drawdown-accounts/eod-drawdown-explained/) · [Daily loss limit](https://apextraderfunding.com/help-center/additional-helpful-items/daily-loss-limit-explained/) · [EOD PA](https://apextraderfunding.com/help-center/eod-trailing-drawdown-accounts/eod-performance-accounts-pa/) · [EOD payouts](https://apextraderfunding.com/help-center/eod-trailing-drawdown-accounts/eod-payouts/) |

## What is and isn't checked

Checked:
- Max loss limit: trails the end-of-day balance, with each firm's lock. Touching the limit, even mid-day, is a breach.
- Daily loss limit: a soft lock for the rest of the day. Trades entered after it was hit are flagged "Needs review".
- Profit target, consistency rules, minimum days and Apex's 30-day limit.
- Payout eligibility, minimum and maximum payout per payout number, and the funded stage's maximum number of payouts.

Rules about breaches:
- A breach is permanent. Later profit can't turn it into a pass.
- It can only be cleared through "Review and clear…", which asks for a reason and logs it in the challenge history.

Not checked (the panel says so):
- News-trading restrictions.
- Contract and scaling limits, because trades don't record contract counts.
- Commissions and fees: P&L is used exactly as entered.
- Trading-hour boundaries: trades are grouped by journal date.

## Uncertain values

- **Apex:** apextraderfunding.com blocks automated page reads, so the Apex values come from search results limited to that domain. They need a manual check.
- **Apex Performance Account drawdown:** the current EOD pages publish no level where the drawdown stops trailing, so it trails without a stop. This may be stricter than Apex's actual rule.
- **Apex Performance Account daily loss limit:** it varies by tier and isn't checked.
- **LucidFlex daily loss limit:** an amount was found only for 100K ($1,800). Other sizes can't turn the limit on.
- **Topstep:** the doubled payout caps for accounts that added the daily loss limit at purchase are a limited-time offer.

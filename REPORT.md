# Executive report: term deposit campaign

## Decision requested
Approve a controlled pilot of targeted calling. Do not roll out the model yet.

## What the data shows
| Group | Conversion |
|---|---|
| All clients | 11.3% |
| Subscribed in a previous campaign | 65.1% |
| Mobile contact | 14.7% |
| Landline contact | 5.2% |
| 1 call attempt | 13.0% |
| 7 or more attempts | 4.6% |

## Model reliability
- Random split: AUC 0.81; the top 20% of clients held 67% of subscriptions.
- Later-period test: AUC 0.63; the top 20% held 31%, against 20% expected at random.
- Conversion rose from 6.4% in the training period to 30.8% in the test period, so conditions changed. The random split overstates likely performance.

## Recommendations
1. Call previous subscribers first.
2. Pilot mobile-first contact and a limit on repeat calls, each against a control group.
3. Test the model on a new campaign and monitor it before wider use.

## Limits
Data is from 2008 to 2010. Differences are associations. Profit needs real cost and value figures from Finance. Month and age patterns may reflect who was selected for calls.

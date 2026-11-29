# AlertSense: AML Alert Triage Prototype (synthetic data)

## Problem
Transaction-monitoring systems raise thousands of alerts, and most are harmless. Reviewers
who read alerts in random order find real cases late and waste time on false alarms.

## What this does
Takes the alerts from a simple rule-based "old system", gives each one a risk score with a plain-language
reason, and ranks them so the riskiest are reviewed first.

## Data (100% synthetic, no real bank or customer data)
- 500 fake customers and about 20,000 fake transactions over 90 days
- 30 customers carry hidden suspicious activity (166 suspicious transactions) in four patterns:
  1. Structuring: several cash deposits just under 10,000 in one week
  2. Rapid movement: a large wire in and almost the same amount wired out the same day
  3. High-risk country: a large wire to a fake high-risk country code
  4. Low-and-slow: many small cash deposits (3,000-4,000) spread over weeks
- Country codes are fake. The patterns are ones I invented and planted myself.

## How it works
1. Old system: alert if amount >= 5,000, OR country is high-risk, OR cash deposit >= 8,000
2. New score (0-100): +40 structuring pattern, +40 same-day money in and out, +25 high-risk country,
   +15 amount far above monthly income, +10 account newer than 90 days
3. Every alert gets a "why_scary" reason, so a reviewer can see why it ranked high
4. Alerts are ranked by score and measured against the planted answer key

## Results
- Old system: 1,554 alerts, only 70 were real, so precision was 4.5%
- Reviewing only the top 20% of ranked alerts (310 alerts) means about 80% less work, and it found
  all 70 real alerted cases. Precision in that top slice was 22.6%.
- Reviewing just the top 5% found 66 of the 70 real alerted cases (94%).
- About 80% of old-system alerts (1,239) carried no extra risk signal, and none were real.
- Structuring and same-day in-and-out alerts had about 94-96% precision. A high-risk country alone gave
  219 alerts with only 4 real, about 2%.

## Blind spot (the most important finding)
96 of the 166 suspicious transactions were never alerted on by the old rules. They were the "low-and-slow"
small deposits. So the top 20% captured only 42% of ALL suspicious activity. Ranking can only reorder
alerts that already exist, so it cannot fix gaps in the alert rules.
Next step I would test: a rule that sums each customer's small cash deposits over six weeks.

## Limitations
- Synthetic data with patterns I planted. The near-perfect catch rate is expected because I wrote
  both the crime patterns and the detector.
- Fake country codes, simple hand-written rules, and no real customer behaviour
- Thresholds and weights are teaching values, not regulatory ones. Real values need real outcome data
- A real deployment would need validation, monitoring and a human reviewer for every decision

## How to run
Upload AlertSense.ipynb to Google Colab and run all cells.

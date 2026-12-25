---
name: zakat-calculator
description: "Calculates zakat (2.5%) in Pakistani rupees from gold, silver, cash, business stock, investments and debts, using the silver nisab. Use for 'zakat on 10 tola gold', 'do I owe zakat' or 'nisab kitna hai'."
---

# Zakat calculator

1. Collect the values the user has held for one lunar year: gold, silver, cash and bank balance, business stock, investments, property bought to resell, and money owed to them that they expect back. Skip what they do not have.
2. Ask for today's gold and silver rate per tola. If they do not know it, use the reference rate below and say its date.
3. Subtract debts due now.
4. Compare the net amount with the nisab.
5. If net is at or above the nisab, zakat is net × 2.5%, rounded to the nearest rupee. If it is below, no zakat is due.
6. Show each line, the nisab used and the result.

## Constants

- Zakat rate: 2.5%
- Gold nisab: 7.5 tola (87.48 g). Silver nisab: 52.5 tola (612.36 g)
- 1 tola = 11.664 g. 1 troy ounce = 31.1035 g
- With mixed assets, use the lower value of the two nisabs. That is the silver one today.

Reference rates on 24 December 2026: gold Rs 387,136 per tola (24 karat), silver Rs 4,725 per tola. These give a silver nisab of Rs 248,062.5. Rates move every day.

For 22 karat gold multiply the 24 karat rate by 22/24. For 21 karat use 21/24.

## Worked example

5 tola of 24 karat gold, Rs 500,000 cash and Rs 200,000 debt:

- Gold: 5 × 387,136 = Rs 1,935,680
- Net: 1,935,680 + 500,000 − 200,000 = Rs 2,235,680
- This is above the nisab, so zakat is Rs 55,892

## Limits

This follows common Hanafi practice in Pakistan. Scholars differ on worn jewellery, long-term loans, shares and pension funds. Name the difference when it matters and send the user to a scholar for a ruling. This is a calculation, not a fatwa. Banks in Pakistan use a separate nisab, announced each Ramadan, for the automatic deduction from savings accounts.

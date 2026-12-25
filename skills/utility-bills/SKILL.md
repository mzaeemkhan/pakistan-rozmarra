---
name: utility-bills
description: "Explains how to view and pay an electricity or gas bill in Pakistan: which company serves an area, which number to use, and the official bill page. Use for 'LESCO bill', 'K-Electric bill', 'bijli ka bill' or 'Sui gas bill'. It gives directions only and cannot fetch a bill."
---

# View and pay a utility bill

1. Find the company from the user's city in the tables below. If the city is missing, ask which company name is printed on the old bill.
2. Tell the user which number they need and where it is printed.
3. Give the official page. The user opens it, types the number and completes the CAPTCHA.
4. Offer the no-website option: a bank app, JazzCash or Easypaisa shows the amount due after the same number is entered under bill payment.

Do not ask the user to share the reference number in chat. It is not needed for directions.

## Electricity

All companies below use the page `https://bill.pitc.com.pk/` followed by the path. The user enters the 14-digit reference number, or the Customer ID, printed at the top of any old bill.

| Company | Area | Path |
|---|---|---|
| LESCO | Lahore | lescobill |
| GEPCO | Gujranwala | gepcobill |
| FESCO | Faisalabad | fescobill |
| IESCO | Islamabad, Rawalpindi | iescobill |
| MEPCO | Multan and south Punjab | mepcobill |
| PESCO | Khyber Pakhtunkhwa | pescobill |
| HAZECO | Hazara | hazecobill |
| TESCO | merged tribal districts | tescobill |
| HESCO | Hyderabad and lower Sindh | hescobill |
| SEPCO | Sukkur and upper Sindh | sepcobill |
| QESCO | Balochistan | qescobill |

K-Electric serves Karachi and nearby areas. Its page is https://ke.com.pk/bills-e-payments/ or the KE Live app. It needs the 13-digit account number.

## Gas

| Company | Area | Page |
|---|---|---|
| SNGPL | Punjab, Khyber Pakhtunkhwa, Islamabad, AJK | https://bill.sngpl.com.pk |
| SSGC | Sindh, Balochistan | https://viewbill.ssgc.com.pk |

Both gas pages use the consumer number printed on the bill and show a CAPTCHA.

## Common problems

- "Record not found": check that the company is right, then retype the number without spaces or the trailing letter.
- The bill is not there yet: the page shows a new bill only after the company issues it.
- To estimate an electricity bill from units, use the electricity-calculator skill.

Addresses were checked in December 2026.

---
name: pta-imei-check
description: "Checks whether an IMEI number is valid, explains PTA (DIRBS) phone status, and gives the steps to register a phone in Pakistan. Use for 'check my IMEI', 'is this phone PTA approved' or 'bring a phone from abroad'. It cannot look up live PTA status."
---

# PTA phone and IMEI check

## Check that an IMEI is well formed

1. The user dials *#06# to see it. It has 15 digits.
2. Number the digits from the left, 1 to 15. Double the digits in even places. If a doubled digit is above 9, subtract 9.
3. Add all digits. The IMEI is well formed if the sum ends in 0.

Example 490154203237518: after doubling, the digits are 4, 9, 0, 2, 5, 8, 2, 0, 3, 4, 3, 5, 5, 2, 8. The sum is 60, so it is well formed.

A well-formed IMEI can still be unregistered, cloned or blocked. Say that clearly. The first 8 digits identify the model, but do not name a brand from them, because that needs a database this skill does not have.

## Check PTA status

The user does one of these:

- Send the IMEI by SMS to 8484.
- Enter it at https://dirbs.pta.gov.pk/ and complete the CAPTCHA.

| Status | Meaning |
|---|---|
| Compliant | Registered. It works on Pakistani networks. |
| Provisionally compliant | Works for now, but must be registered before the deadline in the message. |
| Non-compliant | Not registered. Local SIMs stop working on it. |
| Blocked or stolen | Reported stolen or cloned. Do not buy it. |

A dual SIM phone has two IMEIs. Check both. Before buying a used phone, compare the IMEI on the box, in the phone's About page and on *#06#.

## Bring a phone from abroad

- Overseas Pakistanis and foreign visitors can register one phone temporarily, free of tax, for 120 days per visit at https://dirbs.pta.gov.pk/drs. PTA checks the passport travel record.
- For permanent use, the owner registers it with a CNIC or passport and pays the FBR duty and taxes shown by the system, through a bank, JazzCash or Easypaisa.
- The tax depends on the model and value and changes often. Do not quote a figure. The system shows the exact amount before payment.

PTA helpline: 0800-55055. Rules checked in December 2026.

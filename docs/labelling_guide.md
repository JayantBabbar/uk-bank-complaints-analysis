# Labelling guide (draft: fix after the first 20 cases)
Fill in one row of `data/labels/labels.csv` per decision. Use `yes`, `no` or `not_stated`. Never guess.

## Case facts: what happened
- **first_payment_date**: date of the first scam payment (YYYY-MM-DD, or YYYY-MM if that's all it says)
- **payment_type**: bank_transfer, card, cash, crypto, mixed
- **rules_applied**: mandatory_refund (transfers from 7 Oct 2024), crm_code (the older voluntary refund code), none, not_stated. Use what the ombudsman says, not the date alone.
- **scam_type**: impersonation, investment, purchase, romance, job, other
- **amount_gbp**: total sent to the scammer; **number_of_payments**: how many payments
- **new_payee**: was it the first payment to that person or company?
- **warning_shown**: did the bank show a scam warning before the payment?
- **human_contact**: did bank staff speak or chat to the customer before the payment?
- **days_to_respond**: days from reporting the scam to the bank's first answer

## Ombudsman's findings: what the referee concluded
- **found_payment_unusual**: the payment should have stood out to the bank
- **found_warning_inadequate**: the bank's warning or questions weren't good enough
- **found_wrong_rules**: the bank applied refund rules wrongly
- **found_claim_delayed_or_disputed**: the bank wrongly delayed the claim or denied it was a scam
- **found_poor_service**: poor service or communication
- **found_customer_careless**: the customer was partly or fully responsible

## Outcome
full_refund, partial_refund, service_compensation_only, not_upheld. Use the ombudsman's final decision, not the earlier investigator's view.

## Worked example: DRN-6664089
HSBC, 30 Oct 2026. A caller tricked the customer into two card payments, £6,000 and £3,000.
- payment_type `card`, rules_applied `none`, scam_type `impersonation`, amount_gbp `9000`, number_of_payments `2`
- first_payment_date `2026-03`, warning_shown `not_stated`, human_contact `not_stated`
- found_payment_unusual `no`: the account often had large payments
- outcome `not_upheld`

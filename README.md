# A full finance cycle in RefinePoint: from the first purchase order to the final profit

**The draft profit was ₹23.30 lakh. After all the checks and corrections, it was ₹20.71 lakh.**

Independent project with simulated data | RefinePoint | December 2026

![Ten accounts prepared with zero unexplained difference](images/23c_ten_accounts_prepared.png)

*The end of the project. I prepared these balances with proof, and each one shows 0.00 unexplained.*

## The project in one minute

Tamarind Home is an invented company in Chennai. All its people, bills and amounts are invented too. It buys kitchen appliances and sells them to shops. I worked through its whole finance cycle in RefinePoint, a finance and reconciliation tool:

| Part | Question | What I worked on |
| --- | --- | --- |
| **P2P**, purchase to pay | Did we pay only what we should? | 965 orders, 1,126 deliveries, 1,086 supplier bills |
| **O2C**, order to cash | Did we bill everything, and who owes us? | 120 customers, 2,778 invoices, 2,254 payments |
| **Expenses** | Which staff claims break the rules? | 544 claims, and 4 claims typed by hand |
| **R2R**, record to report | What is the real profit? | 39 accounts, 8 fixed assets, 14 journals |

## What I found

| Finding | How many | ₹ |
| --- | --- | --- |
| Supplier bills entered twice | 9 | 2,07,288.48 |
| Orders billed for more than we received | 18 | 1,28,803.97 |
| Bills with no order or no goods | 13 | 4,86,370.00 |
| Bills with a price more than 1% too high | 14 | 31,255.35 |
| GST to keep on hold, missing from GSTR-2B | 17 bills | 96,996.35 |
| Supplier bills paid twice | 4 | 2,26,206.00 |
| Goods sent but never billed | 13 orders | 1,14,520.00 |
| Goods billed too low | 27 orders | 58,576.00 |
| Sales billed twice or too early | 11 bills | 4,49,860.00 |
| Staff claims refused | 32 | 34,978.00 |

Don't add this column up. Some items are errors, and some are only the size of the bills involved.

## Contents

1. [Purchase to pay](#part-1-purchase-to-pay)
2. [Order to cash](#part-2-order-to-cash)
3. [Staff expenses](#part-3-staff-expenses)
4. [Month-end close with accruals](#part-4-month-end-close-with-accruals)
5. [Mistakes I made and fixed](#mistakes-i-made-and-fixed)
6. [Approved, and still open](#approved-and-still-open)

**About the images:** these are my own screenshots, cropped. Grey boxes hide real people's names. Kavin Rao, Meera Das and Arun Pillai are invented staff. Where I have no screenshot, I show a table and say so.

---

# Part 1. Purchase to pay

## Step 1. Load the orders and deliveries

I imported **965 purchase orders** and **1,126 goods receipts**. There are more deliveries than orders because some orders came in two parts. *(No screenshot.)*

## Step 2. Type 8 supplier bills and watch the three-way match

A **three-way match** compares the order, the delivery and the bill. If all three agree, we can pay. It is like checking a food delivery against your order and the receipt.

![Typing the first supplier bill](images/02a_bill_entry_first_try.png)

*My first bill, before I corrected it. I had typed the price, 720, in the Amount box, so the total showed only 849.60. I moved it to Unit price, and 40 × 720 plus GST gave the right total, 33,984. I also changed the tax type to CGST and SGST.*

![RefinePoint warns about a possible duplicate bill](images/02b_duplicate_bill_caught.png)

*The fourth bill was a test. I typed bill RHP-318 again as "rhp/318". RefinePoint still caught it: "same invoice number written differently". I cancelled this copy, so it could not be paid twice.*

![Payables list with one bill in US dollars](images/02c_payables_wrong_currency.png)

*I looked over the full list and saw that bill AP-000014 was saved in dollars, so the total owed showed $67,850. I opened it and changed the currency to INR. The rows marked "sample" came with the app and are not part of this project.*

![Payables list after the corrections](images/02d_payables_final.png)

*The list after the fix. The Match column shows a different result for each problem. My 7 bills add up to ₹3,09,278. The last row, HOS-318, is sample data.*

| Bill | Result | What happened | What I did |
| --- | --- | --- | --- |
| RHP-318, KA-7721 | Matched | Order, goods and bill agree | Submitted, now approved |
| MP-DEC-26 | No PO | Warehouse rent, which needs no order | Submitted, now approved |
| rhp/318 | Possible duplicate | RHP-318 entered again | Cancelled |
| VEW-1140 | Exception | Agreed price 1,340, charged 1,420 | Kept as a draft |
| MHT-562 | Exception | 44 fans came, 50 were billed | Kept as a draft |
| NH-2207 | Awaiting receipt | The bill came before the goods | Kept as a draft |
| ZHS-905 | PO not found | There is no such order | Kept as a draft |

## Step 3. Check 1,086 supplier bills with 3 rules

Typing 1,086 bills would take days. So I gave RefinePoint the full list and three rules.

![Setting up a new reconciliation](images/03a_new_reconciliation.png)

*I started a new check called "P8 Supplier bill checks". The currency starts as US dollars, so I changed it to INR. I needed only one list here, because the bills are tested against rules and not against another file.*

![The supplier bills file loaded with 1,086 rows](images/03b_supplier_bills_loaded.png)

*The file is loaded: 1,086 rows and 8 columns. I checked the row count before going further. If rows are missing here, every result after it is wrong.*

![The duplicate check being set up](images/03c_duplicate_check_setup.png)

*Setting up the duplicate rule. This is the window before I filled it in. I then chose Bill_Key and changed "If it fails" from Warning to Break. Bill_Key joins the supplier and the cleaned bill number, so NH/1599 and NH 1599 count as the same bill.*

Result, from RefinePoint *(no screenshot)*:

| Rule | Records flagged | What it means |
| --- | --- | --- |
| Duplicates | 18 | 9 bills entered twice, ₹2,07,288.48 before GST |
| Price more than 1% above the order | 14 | ₹31,255.35 extra |
| Order made after the bill | 8 | Someone bought before getting an order |
| **Passed** | **1,046** | |

## Step 4. Did we pay only for what came?

I compared what suppliers billed for each order with the value of the good items we accepted.

![The matching rule using Reference and Amount](images/04a_matching_rule.png)

*The matching rule. Reference, the order number, is mandatory because it says which two rows belong together. Amount then says if they agree. If only the amount is different, the pair is shown as "Values differ" and not lost.*

![Results of bills compared with goods](images/04b_bills_vs_goods_result.png)

*The result: 1,642 records matched, 220 have different values and 24 have no partner. "Not in Goods" means we were billed but nothing came. "Not in Bills" means goods came but the supplier has not billed us yet.*

RefinePoint counts records on both sides, so 1,642 records are 821 matched orders.

- **13 bills had no order or no goods: ₹4,86,370.** We should not pay these.
- **11 orders arrived with no bill: ₹3,44,340.** We still owe this money. It becomes an accrual in Part 4.
- **18 orders were billed for more than we accepted: ₹1,28,803.97.**

## Step 5. Can we take back the GST?

**GSTR-2B** is the government's list of bills that suppliers have reported. If a bill is not there, we can't take back its GST yet. It is like a cashback offer that works only if the shop registers your purchase.

![Results of our GST compared with GSTR-2B](images/05_gst_vs_gstr2b_result.png)

*I matched the GST in our books with the portal. 2,098 records matched, 12 have a different amount and 28 have no partner. "Not in Portal" means the supplier has not reported that bill.*

- **22 bills are only in our books.** 17 are real bills, with ₹96,996.35 of GST to keep on hold. The other 5 are from Zenvista, already rejected in Step 4.
- **6 bills have a wrong GST amount,** ₹12,324 in total.
- **6 bills are only on the portal.** Their goods came, but we have not recorded the bills.

## Step 6. Did we pay any bill twice?

![The settings window of the matching rule](images/06a_match_settings.png)

*The rule settings before I changed them. "Several equally good matches" was set to wait for a person. I changed it to take the first one. If a bill was paid twice, the first payment matches and the second one is left alone. That second payment is what I wanted to find.*

![Results of bills compared with payments](images/06b_bills_vs_payments_result.png)

*1,838 records matched and 192 did not. Most of the 192 are bills we have not paid yet. The important row is B00385: it says "Not in Owed", which means money went out with no bill left to pay. It is a second payment of 1,13,280.*

**Four bills were paid twice:**

| Bill | Paid a second time, ₹ |
| --- | --- |
| B00385 | 1,13,280 |
| B00026 | 45,666 |
| B00493 | 45,312 |
| B00393 | 21,948 |
| **Total** | **2,26,206** |

**Proof of the supplier balance:** 63,12,433.55 not paid − 2,26,206 paid twice = **₹60,86,227.55**.

---

# Part 2. Order to cash

## Step 7. Did we bill everything we sent?

![Results of goods sent compared with goods billed](images/07_sent_vs_billed_result.png)

*I compared goods that left the warehouse with goods we billed. 5,180 records matched, 54 have different values and 24 have no partner. "Not in Billed" means we sent goods and never asked for the money. The last row, SO-70046, was sent at 44,900 but billed at 35,920.*

| Result | Orders or bills | ₹ |
| --- | --- | --- |
| Sent, never billed | 13 | 1,14,520 |
| Billed too low | 27 | 58,576 |
| **Money earned but not billed** | | **1,73,096** |
| Billed twice, or billed before the goods left | 11 | 4,49,860 |

## Steps 8 and 9. Load the customers and their invoices

I imported 120 customers with their credit limits, then all the invoices.

![Importing the customer invoices](images/09_import_customer_invoices.png)

*The import window for 2,778 invoices. I checked that each box was linked to the right column before clicking Import. "Not in the file" is correct for GSTIN, email and PO number, because this file does not have them.*

I switched the credit check off before this import and on again after the payments. In between, it looks as if nobody has paid, and good customers would be marked over their limit.

## Step 10. Load the payments and prove the balance

![Receivables after the payments were loaded](images/10_receivables_after_payments.png)

*After loading 2,254 payments. Customers owe ₹96,14,177.81 on 547 invoices. Unallocated cash is 0, so every payment found an invoice. RefinePoint also opened 23 cases by itself where a customer paid too little.*

**The proof:** 5,04,95,898.12 invoiced − 4,08,81,720.31 received = **₹96,14,177.81**.

2,241 payments named their invoice. The other 13 did not, and were matched by amount.

I don't use the DSO of 1,842.5 days. DSO is the average time customers take to pay. The sales in this data stop in September and I worked in December, so that figure is distorted.

## Step 11. Who pays a little less every time?

![List of short payments by customer](images/11_short_payments.png)

*The short payments. One name keeps coming back: Pearl City Appliances. It cut 2% on 11 payments, ₹4,218.01 in total. One small gap can be a mistake, but eleven are a habit. The list shows 24 cases because one is sample data. The project has 23, worth ₹7,668.01.*

## Step 12. How late is the money?

**Ageing** groups unpaid invoices by how late they are. This table has the figures RefinePoint gave on 27 December 2026. *(Table made from RefinePoint data, not a screenshot.)*

| Days late | Invoices | ₹ | Share |
| --- | --- | --- | --- |
| Not due, or 1 to 30 | 0 | 0 | 0% |
| 31 to 60 | 78 | 16,15,974.60 | 17% |
| 61 to 90 | 345 | 62,12,426.24 | 65% |
| Over 90 | 124 | 17,85,776.97 | 19% |
| **Total** | **547** | **96,14,177.81** | |

Shares are rounded, so they add up to 101%.

## Step 13. Who owes more than we allowed?

![Customers with their credit limits](images/13_customer_credit.png)

*All 120 customers with what they owe, their limit and what is still available. The total agrees with Step 10. The customers on this first screen are all inside their limits. The six that crossed are further down the list and are in the table below.*

| Customer | Owes, ₹ | Limit, ₹ | Over by, ₹ |
| --- | --- | --- | --- |
| Hilltop Household | 1,22,878.12 | 95,000 | 27,878.12 |
| Vivid Home Mart | 1,05,444.80 | 80,000 | 25,444.80 |
| Garden City Electricals | 1,20,124.00 | 95,000 | 25,124.00 |
| Lakeview Home Mart | 1,19,404.20 | 95,000 | 24,404.20 |
| Sri Lakshmi Home Mart | 1,08,276.80 | 85,000 | 23,276.80 |
| Anbu Home Mart | 82,187.00 | 65,000 | 17,187.00 |

*(Worked out from the invoice, payment and customer files.)*

---

# Part 3. Staff expenses

## Step 14. Check 544 claims with 4 rules

Result, from RefinePoint *(no screenshot)*:

| Rule | Records flagged | Refused, ₹ |
| --- | --- | --- |
| Above the limit | 16 | 20,718 |
| No bill for a spend above 500 | 6 | 5,220 |
| Sent after 60 days | 4 | 5,130 |
| The same bill claimed twice | 12, which is 6 pairs | 3,910 |
| **Total** | **38 records, 32 claims refused** | **34,978** |

## Steps 15 and 16. Type 4 claims and test the controls

First I set a practice limit of ₹4,000 for one hotel spend. Then I typed four claims. Three of them had a problem on purpose.

![Starting a new expense claim](images/16a_new_claim.png)

*Starting Claim A. The staff are invented, so I wrote the name in Purpose and set the currency to INR.*

![Claim A with three receipts](images/16b_claim_a_receipts_read.png)

*Claim A. I uploaded three receipt pictures, and RefinePoint read the date, shop and amount from them. It could not decide two categories, so I chose Lodging and Meals myself. The total is 5,320.*

![Claim B shows a hotel limit warning](images/16c_claim_b_hotel_limit.png)

*Claim B. The hotel cost 6,200, and the limit I had set gave a warning. I reduced it to 4,000 and wrote the reason in the description. The other 2,200 is the staff member's own cost.*

![Claim C shows a missing receipt](images/16d_claim_c_no_receipt.png)

*Claim C. I added a cab ride of 640 with no bill. RefinePoint marked it "No receipt", and I could not submit the claim until I removed it.*

![Claim D shows the same receipt in another claim](images/16e_claim_d_same_receipt.png)

*Claim D. I uploaded the meal bill from Claim A again. RefinePoint answered: "The same receipt file is in claim EC-000002". The second row is a phone bill that it could not read, so I typed those details myself.*

![Claim D after the correction](images/16f_claim_d_after_fix.png)

*Claim D after I removed the repeated meal. Only the phone bill of 599 is left. The History section keeps a record of every change, including the receipt I removed.*

| | ₹ |
| --- | --- |
| Asked for | 15,039 |
| Hotel above the limit | −2,200 |
| Cab with no bill | −640 |
| Meal claimed twice | −480 |
| **Submitted, now approved** | **11,719** |

---

# Part 4. Month-end close with accruals

## Steps 17 and 18. Open September and load the balances

![An import that found no accounts](images/18_import_accounts_not_found.png)

*My first import of the balances. It says "0 balances updated" because the 39 accounts did not exist in the app yet. I imported again with "Add accounts I do not have yet" ticked, and all 39 were added.*

Two balances did not agree with the lists from Parts 1 and 2:

| Account | Accounts, ₹ | Our list, ₹ | Gap, ₹ | Cause |
| --- | --- | --- | --- | --- |
| Trade receivables | 96,01,677.81 | 96,14,177.81 | −12,500 | Journal MJ-040 |
| Trade payables | −61,31,227.55 | −60,86,227.55 | −45,000 | Journal MJ-031 |

In both journals, one person had prepared and approved the entry. The company's rule needs two people, so I reversed both.

## Step 19. Load the fixed assets

I imported 8 assets: cost ₹22,44,000, depreciation so far ₹8,37,600. *(No screenshot.)*

## Steps 20 and 21. Write 14 journals

A **journal** is an entry that corrects the accounts. We don't erase the old entry. We add a new one, so the history stays.

![The first seven journals](images/20_first_seven_journals.png)

*The first seven journals. This list shows a dollar sign because I had not set a currency on them. I entered them again in INR, so their final numbers are JE-000017 to JE-000023. The amounts did not change.*

| No. | Journal | Date | Amount, ₹ | Effect on profit, ₹ |
| --- | --- | --- | --- | --- |
| 1 | Reverse two journals that only one person approved | 30 Sep | 57,500.00 | +57,500.00 |
| 2 | Correct supplier bills | 30 Sep | 10,05,420.11 | +15,130.00 |
| 3 | GST and TDS corrections | 30 Sep | 1,33,670.35 | −10,800.00 |
| 4 | Staff claims refused | 30 Sep | 34,978.00 | +34,978.00 |
| 5 | Remove wrong sales | 30 Sep | 8,51,834.80 | −1,28,860.00 |
| 6 | **Accrual:** goods received, not billed | 30 Sep | 3,44,340.00 | −10,200.00 |
| 7 | **Accrual:** goods sent, not billed | 30 Sep | 2,81,776.00 | +64,416.00 |
| 8 | **Accrual:** correct the courier estimate | 30 Sep | 7,900.00 | −7,900.00 |
| 9 | **Accrual:** electricity and loan interest | 30 Sep | 77,500.00 | −77,500.00 |
| 10 | **Prepaid:** insurance for future months | 30 Sep | 72,000.00 | +72,000.00 |
| 11 | Shelves as a fixed asset, and depreciation | 30 Sep | 1,21,266.67 | +46,733.33 |
| 12 | Money set aside for doubtful customers | 30 Sep | 3,14,696.95 | −3,14,696.95 |
| 13 | Reverse the cost accruals | 1 Oct | 4,30,440.00 | October only |
| 14 | Reverse the sales accrual | 1 Oct | 2,81,776.00 | October only |

**Status:** I submitted all 14 journals, and an admin user has approved them in RefinePoint. They are not posted.

**Why accruals?** We used electricity all through September, but the bill comes in October. If we wait for it, September looks cheaper than it was. So we enter a good estimate on 30 September.

**Why reverse them on 1 October?** The real bill arrives in October. If the estimate stays, the same cost is counted twice.

## Step 22. Load the corrected balances

Journals in RefinePoint don't change balances that were imported. So I imported a second file of balances, prepared outside the app, with Journals 1 to 12 included.

![Corrected balances, first part](images/22a_balances_after_part1.png)

*The corrected balances, first screen. The Ledger total at the bottom is 0.00, which means debits and credits are equal. Accrued expenses is now −86,100: courier 8,600, electricity 42,500 and loan interest 35,000.*

![Corrected balances, second part](images/22b_balances_after_part2.png)

*Second screen. New balances from the journals are here: money to recover from staff 31,564, prepaid expenses 72,000, and sales not yet billed 1,73,096. The Supporting column is the proof for each one.*

![Corrected balances, third part](images/22c_balances_after_part3.png)

*Third screen. Trade receivables is now 90,83,343.01 and agrees with its list. Trade payables still shows 10,31,294.11 unexplained, which I solve in the next step.*

## Step 23. Prove 11 balances

In an exam, the answer alone is not enough. You show your working. This step does the same for each balance.

![The page for accrued expenses](images/23a_accrued_expenses_page.png)

*The page for one account, before I wrote the note. The ledger and the proof are both −86,100, so the unexplained difference is 0.00. I wrote what the amount is made of, saved it and clicked Prepare. I did the same for the other accounts.*

![The page for trade payables with reasons for the difference](images/23b_trade_payables_reasons.png)

*Trade payables, halfway through. The old supplier list does not have my corrections, so I add the reasons. After the first one, the gap falls from 10,31,294.11 to 25,874, and the second one is exactly 25,874. I had left the kind as "Timing" here. I corrected both to "Adjustment", because these gaps will not clear by themselves.*

| Trade payables | ₹ |
| --- | --- |
| Supplier list from Step 6 | −60,86,227.55 |
| Supplier bills corrected, Journal 2 | +10,05,420.11 |
| GST and TDS corrections, Journal 3 | +25,874.00 |
| **Balance in the accounts** | **−50,54,933.44** |
| **Unexplained** | **0.00** |

The first image on this page shows the 10 other accounts. Trade payables was the 11th. All 11 ended as **Prepared** with 0.00 unexplained.

## The final result

| | ₹ |
| --- | --- |
| Draft profit | 23,29,938.65 |
| Journals 1 to 12 together | −2,59,199.62 |
| **Corrected profit** | **20,70,739.03** |

RefinePoint does not show the profit as one figure on these pages. It is the total of the sales and cost accounts.

---

# Mistakes I made and fixed

1. **Price in the wrong box.** I typed a unit price as the full amount. The small total made it clear.
2. **Wrong currency.** One bill was saved in dollars. I saw it when the total owed showed a $ sign.
3. **Accounts not added.** My first balance import updated nothing, because I had missed one tick box.
4. **Wrong kind of difference.** I left two corrections as "Timing" and changed them to "Adjustment".

**What I learnt:** look at the total after every step. Three of these four mistakes were visible in a total or a count.

# Approved, and still open

RefinePoint does not let me approve my own work, so an admin user did it. This was the status on 28 December 2026:

| What I submitted | Status |
| --- | --- |
| 14 journals | **Approved**, not posted |
| 4 staff claims, ₹11,719 | **Approved**, not paid |
| 3 supplier bills, ₹1,30,744 | **Approved**, not paid |
| 11 balances | Prepared, still waiting for a review |

- September is still open, not locked. 28 accounts have no proof yet.
- No money was paid or recovered. This is a practice company.

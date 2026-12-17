# Finance projects: what to build, in order

Made on 17 December 2026 from `Fintech Project.md` and the `FinTech_Payment_Settlement_Platform_Project_Guide` in `D:\check\later`. AI projects are in the other file, `1_AI_Engineer_Build_Plan.md`.

## The answer in one table

**One platform, one repo, four parts.** Each part works alone and can be shown in an interview.

| Order | Part | What it proves | Time* |
|---|---|---|---|
| **1. Start here** | **Wallet and Ledger**: accounts and safe money transfer | Transactions, locking, double entry, idempotency | 4 weeks |
| **2. Next** | **Payment Gateway**: merchants, payments, fees, refunds, webhooks | State machine, API design, working with a provider | 4 weeks |
| **3. Next** | **Settlement and Payout**: what each merchant gets, and paying it once | Batch jobs, unknown results, approvals | 4 weeks |
| **4. Last** | **Reconciliation and Release**: compare with the bank file, events, deployment | File matching, outbox, Kafka, monitoring | 4 weeks |

*At about 2 to 3 hours a day. Your guide also plans 16 weeks. These are estimates.

## Why this order

- Your guide builds payments first and the ledger after. I put the **ledger first**, because every later part writes to it. If the ledger is right, the rest is easier.
- Part 1 alone answers the most asked fintech question: "Two transfers happen at the same time. What happens?"
- Kafka comes last. First the money must be correct.

## What I left out, and why

| Idea in your notes | Decision |
|---|---|
| Separate Digital Banking app | Its core is part 1 |
| Fraud detection | It is AI project 4. In part 2 you only add a simple risk check |
| Loan and credit system | Optional, after part 4, if you apply to a lending company |
| Wealth and investment platform | Skip. It shows less backend depth |
| Microservices from the start | No. One app with clear modules; split only with a real reason |
| Redis, Elasticsearch, Spring Cloud | Only when a step needs it |

## Decide this first: Java or Node.js?

| | Java + Spring Boot (your notes) | Node.js + NestJS |
|---|---|---|
| Speed to build | Slower, you are learning it | Faster, you know it |
| Resume | Turns "familiar with Java" into proof | Makes your main skill deeper |
| Good for | Banks and big fintech companies | Product companies, your present profile |

**My advice:** choose Java if you really want to apply for Java or bank jobs. If not, choose NestJS; the money ideas are the same, and interviewers ask about those. Choose once and do not change in the middle. **The steps below work for both.**

| Need | Java | Node.js |
|---|---|---|
| API | Spring Boot | NestJS |
| Database access | Spring Data JPA + JDBC | Drizzle or Prisma + SQL |
| Migrations | Flyway | Drizzle or Prisma migrations |
| Money | `BigDecimal` | `decimal.js`, or integer paise |
| Batch jobs | Spring Batch | BullMQ |
| Tests | JUnit 5 + Testcontainers | Jest + Testcontainers |

Java 25 (LTS) is already on your computer. Take the current Spring Boot version from start.spring.io, not from an old tutorial.

## Rules (never break these)

1. **Only a simulation.** No real bank, no real money, no real customer. Every screen says "DEMO".
2. Never store a card number, CVV, PIN or bank password.
3. Money is `NUMERIC` in the database and `BigDecimal` (or a decimal type) in code. Never float or double.
4. Every journal balances: total debit = total credit.
5. Never edit or delete a finished ledger entry. Make a correction entry.
6. A payment is settled once. A payout is paid once.
7. Every change saves who, when and why.
8. Do not say you have bank experience. Say: "I built a simulation to learn this properly."

## Words you must know

| Word | Simple meaning |
|---|---|
| Authorize | The bank says yes; the money is held |
| Capture | The payment is confirmed and taken |
| MDR / fee | What the gateway charges the merchant |
| Settlement | Calculate what the merchant must get |
| Payout | Send that money to the merchant's bank |
| Reconciliation | Compare our records with the bank's file |
| Chargeback | The customer disputes the payment |
| T+1 | Settled one business day after the payment |
| Idempotent | Doing it twice gives the result of doing it once |

**Payment, settlement and payout are three different things.** Interviewers check this.

## The one example to remember

| Line | Amount |
|---|---|
| Customer pays | ₹10,000.00 |
| Fee | − ₹150.00 |
| GST on the fee (18%) | − ₹27.00 |
| Other adjustment | − ₹23.00 |
| **Merchant gets** | **₹9,800.00** |

These numbers are only an example, not a real fee plan.

---

# Part 1. Wallet and Ledger

**Problem:** Move ₹10,000 from A to B. Never lose money, never create money, also when two requests come together.

```
POST /transfers ─► check key ─► lock both accounts ─► check balance ─► journal: debit A, credit B ─► commit
```

In this ledger a customer's balance is money **we owe** them. So a debit makes A's balance smaller and a credit makes B's bigger.

**Tables:** `users`, `accounts`, `journals`, `entries`, `idempotency_records`, `audit_logs`

| Step | Build | Finished when |
|---|---|---|
| 1 | Repo, app, PostgreSQL in Docker Compose, migrations, `/health` | One command starts it |
| 2 | Login and roles: ADMIN, OPS, MERCHANT, CUSTOMER | A customer cannot read another customer's account |
| 3 | On paper: account types, and the debit and credit for each event | One page in `docs/`, before code |
| 4 | Journals and entries; refuse a journal that does not balance | A test with a wrong journal fails as it should |
| 5 | Transfer in one database transaction | If the app stops in the middle, nothing is half done |
| 6 | Lock both accounts, always in the same order (smaller id first) | 100 transfers at once: the total money is the same, and no deadlock |
| 7 | Idempotency key: same request returns the first answer; a different body gives 409 | Sending the same request 10 times moves money once |
| 8 | Statement with paging, and an audit log | Balance equals the sum of the entries |
| 9 | API docs (Swagger), tests in GitHub Actions, README | **v0.1. You can show this in an interview** |

**Interview questions:** Why not just update the balance? Optimistic or pessimistic lock? Which isolation level? What is a deadlock, and how did you avoid it? Why not float?

---

# Part 2. Payment Gateway

**Problem:** A shop sends a payment request. The provider can say yes, say no, or not answer.

```
shop ─► POST /payments ─► CREATED ─► fake provider ─┬─► CAPTURED ─► journal + fee ─► webhook to the shop
                                                    ├─► FAILED
                                                    └─► no answer ─► ask again by reference
```

**New tables:** `merchants`, `fee_plans`, `fee_rules`, `payments`, `payment_events`, `refunds`, `webhook_deliveries`

| Step | Build | Finished when |
|---|---|---|
| 1 | Merchants, with API keys saved as a hash | A wrong key gets 401; one merchant never sees another |
| 2 | Payment states and the allowed moves, in code | FAILED to CAPTURED is refused |
| 3 | Fake provider: success, fail, slow, no answer | You can choose the result for each test |
| 4 | Capture writes the ledger journal | Payment total = ledger total |
| 5 | Fees with dates, GST and one rounding rule | The ₹10,000 example gives the right fee and GST |
| 6 | Full and partial refunds | Refunds can never be more than the payment |
| 7 | Signed webhooks, tried again with longer waits | The shop can check the signature; a repeat does no harm |
| 8 | Simple risk check: amount and speed, gives "review" | A strange payment waits for a person |
| 9 | Example requests, also for failures; update README | **v0.2** |

**Interview questions:** The client times out, what now? How does a webhook stay safe? Why keep the events? Why must you not hold a database transaction open while you call the provider?

---

# Part 3. Settlement and Payout

**Problem:** Each day, calculate what every merchant gets and pay it exactly once.

```
captured payments ─► choose eligible (T+1) ─► batch + details ─► total = sum? ─► approval ─► payout ─► fake bank
                                                                                               └─ no answer: ASK, do not pay again
```

**New tables:** `settlement_batches`, `settlement_details`, `payouts`, `payout_attempts`

| Step | Build | Finished when |
|---|---|---|
| 1 | Rules: which payments can be settled (cut-off time, hold, dispute) | Each rule has a test |
| 2 | Make a batch and its details, with a saved copy of the calculation | Batch total = sum of details |
| 3 | A database rule: one payment in one batch only | Two jobs at once cannot take the same payment |
| 4 | Approval: the person who made the batch cannot approve it | A test proves it |
| 5 | Payout with its own idempotency key; save every attempt | A retry never pays twice |
| 6 | No answer from the bank: state UNKNOWN, ask by reference first | **The best story in this project. Test it well** |
| 7 | Refund after settlement: take it from the next batch; allow a negative balance | Example written in the docs |
| 8 | Batch job that can stop and start again | Kill it in the middle; no double work |
| 9 | Test with 100,000 payments; measure the time, then improve the query | Before and after numbers in the README. **v0.3** |

**Interview questions:** The bank paid but your app timed out, what do you do? How do two jobs not settle the same payment? A refund comes after the payout, then what?

---

# Part 4. Reconciliation and Release

**Problem:** Does our record match the bank's file? Find the differences and let a person solve them.

```
bank CSV ─► check file ─► match by reference ─┬─ matched
                                              └─ missing / wrong amount / duplicate ─► case ─► person solves it, with a reason
```

**New tables:** `recon_files`, `recon_items`, `recon_cases`, `outbox_events`

| Step | Build | Finished when |
|---|---|---|
| 1 | Make fake bank files, with mistakes on purpose | Files for every type of difference |
| 2 | Upload: check size, format, and the same file twice | A second upload is refused |
| 3 | Match, and mark each row: matched, missing here, missing there, wrong amount, duplicate | Counts are right on your test files |
| 4 | Cases for a person to solve; never change the ledger by itself | Every solution has a name and a reason |
| 5 | Outbox: save the event in the same transaction as the change | Stop the app after the commit; the event still goes out |
| 6 | Kafka, with a consumer that can get an event twice | A repeat does nothing |
| 7 | Small admin screen in React: batches, payouts, cases | The whole demo works on screen |
| 8 | Metrics, logs with a request id, no secrets in logs | You can follow one payment through all steps |
| 9 | One full test: payment → settlement → payout → reconciliation | It runs in GitHub Actions |
| 10 | Deploy or record a 3 to 5 minute video | **v1.0** |

**Interview questions:** Why the outbox pattern? Exactly once or at least once? What do you do with a ₹1 difference? Why one app and not microservices?

---

# How to explain it (90 seconds, after it is finished)

> "I built a payment platform as a simulation, with no real money. A merchant takes a payment, the system calculates fees, makes a daily settlement, pays the merchant and compares with the bank's file. All money goes through a double-entry ledger that is never edited. The hard part was doing things exactly once. If the bank does not answer, I do not pay again; I ask by reference first. I tested this with parallel requests and by stopping jobs in the middle."

Say only the parts you have finished. For planned parts say "next".

**Resume line (fill after you measure):** "Built a payment and settlement simulation with a double-entry ledger, idempotent APIs and restartable batch jobs; __ parallel transfers tested with no lost or duplicate money."

# Finished means (every part)

- [ ] One command starts it
- [ ] Tests include parallel requests and a stopped job
- [ ] Every table change is a migration
- [ ] README has a diagram, the tables, the choices and the limits
- [ ] Only fake data, and "DEMO" is visible
- [ ] You can draw the flow and explain it without looking

# Where this fits with the AI plan (one project at a time)

| Order | Build | From |
|---|---|---|
| 1 | Call Search (small RAG) | AI 1 |
| 2 | Knowledge Assistant | AI 2 |
| **3** | **Wallet and Ledger** | **Finance 1** |
| **4** | **Payment Gateway** | **Finance 2** |
| 5 | Operations Agent (uses this payment data) | AI 3 |
| **6** | **Settlement and Payout** | **Finance 3** |
| **7** | **Reconciliation and Release** | **Finance 4** |
| 8 | Fraud Detection (joins both) | AI 4 |

# Your first day

1. Decide: Java or Node.js. Write the reason in the README.
2. Make the folder `D:\projects\fintech-payment-platform` and a GitHub repo.
3. Start PostgreSQL in Docker and make `/health` return OK.
4. On paper, write the debit and credit for: deposit, transfer, withdrawal.
5. Commit.

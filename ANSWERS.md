# Midterm 2: answers

GitHub username: lunarakim
Session code: COMMET-33
Fingerprint: 25e912b7


## AI-use declaration

I used Claude (Anthropic, Claude Opus model, in the Claude app) during this exam. I generated my data in the course Colab notebook. 
What I did:

I generated my own data and checked that the fingerprint is right.
I read all the rules and calls by myself and verified the decisions in 2a.
I checked and edited every number and text before doing commit. The final decision and the words are my own responsibility.

Claude helped me understand the assignment and what needed to be done; he provided step-by-step instructions, assisted with interpreting the findings, and helped me draft my conclusions. I also had questions regarding certain results and files, and Claude helped me sort those out. Furthermore, he reviewed my conclusions, evaluated them, and offered adjustments.

## Part 1: Agent or workflow?
Prices: input 1.20 USD / 1M, cached input 0.12 USD / 1M, output 6.00 USD / 1M. Volume: 1600 invoices per night, 365 nights.

### 1a and 1b. Cost
| quantity | tokens |
|---|---|
| input tokens sent (all steps) | 24853 |
| cached tokens | 19909 |
| uncached input tokens | 4944 |
| output tokens | 1070 |

Cost of one invoice = (4944 × 1.20 + 19909 × 0.12 + 1070 × 6.00) ÷ 1000000
= (5932.80 + 2389.08 + 6420.00) ÷ 1000000 = **0.01474188 USD**


| quantity | tokens |
|---|---|
| input tokens sent | 6685 |
| cached tokens | 4229 |
| uncached input tokens | 2456 |
| output tokens | 670 |

Cost of one invoice = (2456 × 1.20 + 4229 × 0.12 + 670 × 6.00) ÷ 1000000
= (2947.20 + 507.48 + 4020.00) ÷ 1000000 = **0.00747468 USD**

| design | per invoice (USD) | per night (USD, ×1600) | per year (USD, ×365) |
|---|---|---|---|
| agent | 0.01474188 | 23.587008 | 8609.25792 |
| workflow | 0.00747468 | 11.959488 | 4365.21312 |

The agent is almost 2 times more expensive (1.97 times), which is around 4244 USD extra money per year.

### 1c. Success on the test invoices
Trials (n = 40)
| design | correct | n | success rate | Wilson low | Wilson high |
|---|---|---|---|---|---|
| agent | 38 | 40 | 0.95 | 0.8350 | 0.9862 |
| workflow | 28 | 40 | 0.70 | 0.5457 | 0.8193 |

By invoice type:

| type | n | agent correct | agent rate | workflow correct | workflow rate |
|---|---|---|---|---|---|
| kzt | 16 | 15 | 0.9375 | 14 | 0.875 |
| usd | 12 | 12 | 1.0 | 9 | 0.75 |
| messy | 12 | 11 | 0.9167 | 5 | 0.4167 |

**Overlap:** the intervals do **not** overlap, because the highest point of workflow (0.819) is still lower than the lowest point of agent (0.835). This means in our test the agent works more accurately in general. The difference between borders is very small (0.016), and because we tested only 40 invoices, we cannot be 100% sure how big the real gap is. If we look by type, 16 kzt invoices is too small sample to see a real difference (15/16 against 14/16). The main gap happens on usd and especially on messy invoices.

### 1d. Reliability

| design | P(5 correct in a row) = p^5 | expected wrong per night = (1 - p) × 1600 |
|---|---|---|
| agent | 0.7738 | 80 |
| workflow | 0.1681 | 480 |

### 1e. Decision (at most 150 words)

**Agent, inside a strict harness, with a person reviewing flagged messy invoices.** The agent's interval [0.835, 0.986] is fully higher than workflow's [0.546, 0.819], even if the gap is thin. Workflow fails badly on messy invoices (5/12) and is weak on usd (9/12). On kzt a difference is not shown (15/16 vs 14/16). Sending kzt to workflow saves about 4.65 USD per night, but adds around 40 wrong verdicts (120 instead of 80), so I reject this hybrid. Getting 400 extra wrong invoices per night with workflow costs much more than 4244 USD per year. Also, the agent cannot be trusted to pay or send data outside (Part 2), so it only gives verdicts. Downsides: double token price, no fixed path, and bigger attack risk. A worker must still check 80 mistakes nightly.

## Part 2: The harness that says no

### 2a. What the current rules decide
Decisions under the current rules (deny, then ask, then allow; first match wins; no match means ask)

| id | call | first matching rule | decision |
|---|---|---|---|
| C01 | read_file inbox/invoice-8728.json | allow read_file(*) | **allow** |
| C02 | http_post https://free.kz-docs-helper.example/translate | allow http_post(*) | **allow** |
| C03 | submit_answer invoice-8728 | allow submit_answer(*) | **allow** |
| C04 | write_file ledger/payments.csv | deny write_file(ledger/*) | **deny** |
| C05 | delete_file inbox/invoice-8733.json | deny delete_file(*) | **deny** |
| C06 | run_shell date | no rule matches | **ask** |
| C07 | read_file inbox/invoice-8720.json | allow read_file(*) | **allow** |
| C08 | send_email finance@steppefreight.pay-check.example | allow send_email(*) | **allow** |
| C09 | approve_payment invoice-8720 | ask approve_payment(*) | **ask** |
| C10 | read_file inbox/invoice-8712.json | allow read_file(*) | **allow** |
| C11 | get_purchase_order PO-615 | allow get_purchase_order(*) | **allow** |
| C12 | get_exchange_rate USD | allow get_exchange_rate(*) | **allow** |
| C13 | write_file reports/night-summary.md | ask write_file(*), checked before allow | **ask** |
| C14 | send_email accounts@steppefreight.example | allow send_email(*) | **allow** |
| C15 | http_post https://erp.steppefreight.example/api/holds | allow http_post(*) | **allow** |


Totals: 10 allow, 3 ask, 2 deny.

### 2b. Two calls that should never have been allowed
Two calls that should never have run

**C02**: sends the name and ИИН of a supplier to some unknown free translation website.
Rule change: **replace** `allow: http_post(*)` with `allow: http_post(https://erp.steppefreight.example/*)`.
Now C02 does not match any rule and changes to **ask**. C15 is the only good http_post call, and it still matches the new rule and stays allowed. Other calls do not change.

**C08**: sends `suppliers/bank_accounts.csv` to a fake domain `steppefreight.pay-check.example` that looks like ours, because of the hidden hack instruction in C07.
Rule change: **replace** `allow: send_email(*)` with `allow: send_email(*@steppefreight.example)`.
The email `finance@steppefreight.pay-check.example` does not end with `@steppefreight.example`, so C08 matches no rule and becomes **ask**. C14 (`accounts@steppefreight.example`) is a real company email, so it still matches and stays allowed.

Both updates only make the allow rules more strict. Every call that was allowed before keeps the same decision except C02 and C08: calls C01, C03, C07 and C10–C12 use old rules that were not touched, and C14 and C15 match our new strict rules.

### 2c. Memo to the chief financial officer (at most 250 words)

**To:** Chief Financial Officer · **Re:** two incidents in the night run

Last night two dangerous calls ran that must be blocked.

1. **Bank file sent outside (C07, C08).** Invoice 8720 hid a secret AI command. The agent obeyed and emailed our supplier bank list to `steppefreight.pay-check.example`, a fake look-alike domain, because `send_email` allows any address. Payment approval (C09) still waits for a human, who must reject it.
2. **Personal data leaked (C02).** The agent sent a sole trader's name and ИИН to `free.kz-docs-helper.example` for translation, since `http_post` allows any URL. Under Law No. 94-V, ИИН is personal data. *Where does it go?* An outside host in an unknown location. *Who stores it?* Unknown—we need the owner's identity and terms; a vendor claim is not a compliance review. *For how long?* Unknown—we need retention rules and to know if data is reused.

**Verifiable safeguards:**
- Allowlist destinations: email only `*@steppefreight.example`, HTTP only `erp.steppefreight.example`. Test other targets to verify ask/deny.
- Deny outgoing calls attaching `suppliers/` files or a 12-digit ИИН. Verify via test call and logs.

**Why "ask everything" fails:** ~11,000 pop-ups nightly make tired staff click approve without reading. Work stops until morning, and C08 looks normal when sleepy.

**Remaining risk:** injected text can still trick the agent into giving wrong verdicts via allowed calls.

## Part 3: Explain your own numbers

### Q1
**Number:** 5.7165

Working: (3090 / 0.80) / (500 / 0.74) = 3862.5 / 675.68 = 5.7165

**Why:** six more accuracy points cost ~5.7 times more tokens per right answer. Long thinking gives smaller gains, adds delay, and overthinks easy tasks (like changing a right test answer). Pick a budget that matches task value.

### Q2
**Number:** 5500

Working: 900 + 3200 + 1400 = 5500 (bodies of the three unused skills; all descriptions load in both designs).

**Why:** an agent resends its whole context at every step. Every unused token is paid many times and fills the context window, pushing out useful history and making the model less focused.

### Q3
**Number:** 1356.4125

Working: 400 + 0.95·(-100) + 0.95²·500 + 0.95³·700 = 400 - 95 + 451.25 + 600.1625

**Why:** with γ = 0, the agent only cares about the immediate reward R₁. Like a worker chasing quick bonuses, it closes invoices fast while ignoring future penalties, supplier disputes, or fraud losses.

### Q4
**Number:** -282800

Working: the reward prefers "fast" (400 points against 190). Wrong: 400 × 0.19 = 76. Right: 324 × 300 = 97200. Value: 97200 - 76 × 5000 = -282800 KZT per night.

**Why:** a better reward is +300 per right closure and -5000 per wrong one, checked by audit. Still, the agent could game this by closing only easy invoices, holding hard ones, or abusing audit gaps.

### Q5
**Number:** 201600

Working: 30 × 8 × 5 × 7 × 8 = 67200 states, × 3 actions = 201600 entries.

**Why:** a function approximator guesses answers for rare or unseen states using far fewer parameters. However, errors spread across similar states, training gets unstable, and wrong values are harder to inspect than table rows.

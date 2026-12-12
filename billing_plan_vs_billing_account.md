# VeriDex Billing Plan, Billing Account & Party — Complete Story, Scenarios & Architecture Conclusions

> **Characters in This Story (No Fictional Names):**
> * **Carrier:** Risk uthane wali Insurance Company (Apna Tenant bhi chala sakti hai)
> * **MGA:** Policy underwrite, bind aur manage karne wali Company (Apna Tenant chalati hai)
> * **Broker:** Deal laane wala Agent / Intermediary
> * **Insured:** Policy kharidne wala Asli Customer

---

## Part 1: Ek Poori Story — Day-0 Setup se Lekar Har Real-World Twist Tak!

### Scene 1: Day-0 Setup (Pehli Policy Aane Se Pehle)
Subah MGA apna VeriDex Accounting Portal setup kar raha hai.
* **MGA Admin** **`BILLING -> Billing Plans`** me jakar apne `billing.billing_plan` menu card banata hai (`owner_tenant_id = MGA`):
  1. `FULL_PAY` (`bill_type = 'direct'`, `installment_count = 1`, `down_payment_pct = 100%`, `installment_fee = $0`, `USD`)
  2. `10_PAY` (`bill_type = 'direct'`, `installment_count = 10`, `down_payment_pct = 20%`, `installment_fee = $5`, `USD`)
  3. `AGENCY_4_PAY` (`bill_type = 'agency'`, `installment_count = 4`, `down_payment_pct = 25%`, `installment_fee = $0`, `USD`)
* **MGA Collections Admin** **`COLLECTIONS -> Dunning Plans`** me state-wise (`US-TX`, `US-CA`) grace days aur notice steps set karta hai. *(Yeh PAS me nahi, `billingdb` me isliye hain kyunki kishtein banana aur late payment notices bhejna Receivables ka kaam hai, Underwriting ka nahi!)*
* **Important:** Day-0 par kisi bhi Insured ya Broker ka **`billing.billing_account` pehle se create nahi kiya jata!** Sirf rules (`billing_plan`, `dunning_plan`) banaye jate hain.

---

### Scene 2: Broker Nayi Deal Laya + Insured Naya Hai + Direct Bill Hai!
Dopahar ko **Broker** ek naye **Insured** ki deal laata hai (`$10,000` Premium + `$250` Fee = `$10,250`).
1. **Quote / Submission Time (`PlatformDB`):** Broker Quote screen par naye Insured ki details (Name, Email, Address, State) dalta hai. Yahin par **`party.party`** aur **`party.account`** create hokar Quote se attach ho jati hain! *(Abhi tak `billing_account` nahi bana hai, kyunki quote reject bhi ho sakta hai).*
2. **Plan Selection:** Broker Quote par `bill_type = 'direct'` chunta hai, toh UI sirf MGA ke Direct Plans (`FULL_PAY`, `10_PAY`) dikhata hai (`AGENCY_4_PAY` chhupa rehta hai). Broker `10_PAY` select karta hai.
3. **Bind Click (`bind_policy` Event):** Insured haan bolta hai, aur MGA **Bind** dabata hai. PAS `bind_policy` event bhejta hai jisme **already-created `payer_party_id = Insured`**, `bill_type = 'direct'`, `billing_plan_code = '10_PAY'`, aur `currency_code = 'USD'` packed hote hain.
4. **Bind ke Baad (`billingdb`):** Billing Consumer check karta hai: *"Kya `(MGA_Tenant, Insured, direct, 10_PAY, USD)` ka `billing_account` pehle se hai?"*
   * **Nahi mila** &rarr; System ab auto-create karta hai **`billing.billing_account`** (`payer_party_id = Insured`, `bill_type = 'direct'`, `billing_plan_id = 10_PAY`, `status = 'pending_bind'`).
   * **Naam kahan se aata hai?** `billing_account` khud naam store nahi karta — woh `payer_party_id` se `PlatformDB: party.party` ka naam read karta hai jo Broker ne Quote ke time already banaya tha!
5. **Broker ko Commission Kaise Milega?**
   * Insured seedha MGA ko paisa deta hai. Policy issue hone par MGA `Commission Earned` me Broker ka `15%` (`$1,500`) book karta hai aur **`FIDUCIARY -> Disbursements`** (Check/ACH) se Broker ko alag se pay karta hai!

---

### Scene 3: Twist #1 — Broker Agency Bill Par Deal Laya (`bill_type = 'agency'`)!
Agli deal me **Broker** kehta hai: *"Is baar Insured ko bill mat bhejna — yeh **Agency Bill** hai, main khud collect karke net paisa dunga!"*
* **Bill kiske liye banega?** **Broker** ke naam par (`payer_party_id = Broker`, `bill_type = 'agency'`, `billing_plan = AGENCY_4_PAY`). Insured ko bill nahi jayega!
* **Amount (Netting):** Broker apna `15%` commission (`$1,500`) pehle hi kaat kar MGA ko sirf **Net `$8,750`** bhejega (`$10,000 + $250 - $1,500`). Baad me MGA ko Broker ko alag commission check nahi bhejna padega!
* **Bind par kya hoga?**
  * *Credit Agency (`down_payment_pct = 0%`, Net-30):* Bind par Invoice + AR book hote hi PAS **turant Policy issue** kar deta hai; Broker statement date par pay karta hai.
  * *Bind-on-Payment Agency (`down_payment_pct = 100%`):* Broker pay karega, tabhi Policy issue hogi.
* **Plan Layering Twist (MGA `4-Pay` vs Broker `10-Pay`):**
  * Maan lo MGA ne Broker ko `AGENCY_4_PAY` diya, par Broker ne apne Insured ko `10-Pay` de diya!
  * **MGA ke `billingdb` me sirf `MGA <-> Broker (4-Pay)` chalega.** Broker Insured se 10 kishtein apne portal (`BrokerPortalDB`) me collect karke MGA ki 4 kishtein time par bharta rahega!

---

### Scene 4: Twist #2 — Broker Khud Apni Office Policy Direct Bill Par Kharidta Hai!
Ab socho wahi **Broker** apni khud ki office ke liye Cyber Insurance MGA se **`bill_type = 'direct'`** par kharidta hai!
* Yahan ek hi `payer_party_id` (**Broker**) ke paas **2 valid accounts** honge:
  1. `BA-AGENCY` (`payer_party_id = Broker`, `bill_type = 'agency'`) — clients ki policies ke liye.
  2. `BA-DIRECT` (`payer_party_id = Broker`, `bill_type = 'direct'`) — apni khud ki office policy ke liye!

---

### Scene 5: Twist #3 — Same Insured Alag Plan (`FULL_PAY` + `10_PAY`) ya Alag Currency (`USD` + `CAD`) Leta Hai!
1. **Different Plan:** Insured apni Auto Policy `FULL_PAY` (`direct`) par aur Property Policy `10_PAY` (`direct`) par leta hai. Kyunki `billing_plan_id` `billing_account` table par hai, dono ka installment cycle alag rakhne ke liye **2 alag Direct accounts** (`FULL_PAY` account & `10_PAY` account) bante hain — aur agar teesri policy bhi `10_PAY` par aaye toh woh `10_PAY` account me **reuse** ho jati hai!
2. **Different Currency:** Agar Insured ek policy `USD` me aur doosri `CAD` me le, toh **alag `billing_account` banana MANDATORY best practice** hai (kyunki `USD` aur `CAD` balances kabhi ek account me mix nahi ho sakte!).

---

### Scene 6: Carrier as SaaS Tenant (`Carrier -> MGA` vs `Carrier -> Insured`)
Agar **Carrier** khud VeriDex SaaS use kar raha hai, toh Carrier apna `billing_plan` catalog banayega (`owner_tenant_id = Carrier`):
* Carrier jab seedha **Insured** ko bill kare &rarr; `bill_type = 'direct'` (`payer = Insured`).
* Carrier jab **MGA** ke through beche &rarr; Carrier ke liye **MGA uski `agency` hai** &rarr; `bill_type = 'agency'` (`payer = MGA`)!

---

## Part 2: Saare Architectural Doubts & Final Conclusions (Easy Recall Cheat-Sheet)

### Doubt 1: `bill_type` Dono Tables (`billing_plan` aur `billing_account`) me Kyun Hai? Sirf Plan me Kyun Nahi?

* **Theory (3NF Normalization) me aap kahan sahi the:** Agar `billing_account` me `billing_plan_id` already FK hai, toh `bill_type` duplicate lagta hai aur bina guard ke mismatch risk paida kar sakta hai.
* **Lekin `billing_account` se `bill_type` hatane par 3 Real Problems aati hain:**
  1. **SQL Duplicate Lock & Race Condition Problem:** Ek hi `Broker` ke paas `1 direct` aur `1 agency` account ho sakta hai, par 2 duplicate accounts nahi hone chahiye. SQL Server do alag tables (`billing_account` + `billing_plan`) ko mila kar `UNIQUE` index nahi bana sakta! Parallel `bind_policy` events aane par race condition me duplicate accounts ban sakte hain.
  2. **Plan Switch Corruption:** Agar `billing_account` ka apna `bill_type` na ho, toh API bug se `UPDATE billing_account SET billing_plan_id = 'AGENCY_4_PAY'` karne par ek `direct` account silently `agency` me badal jayega aur purani invoices corrupt ho jayengi!
  3. **Extra JOINs & UI Filter:** Quote/Bind time (`billing_account` banne se pehle) dropdown filter karne ke liye `billing_plan.bill_type` chahiye, aur fast account/invoice queries bina `billing_plan` join kiye `billing_account.bill_type` se chalti hain.

### Doubt 2: Mismatch Rokne aur Duplicate Rokne ka Exact SQL Solution Kya Hai?

Dono tables me `bill_type` rakh kar yeh **2 SQL Locks** lagane se 100% perfection milti hai:
1. **Duplicate Account Rokne ka Lock (5-Field Production Key):**
   ```sql
   UNIQUE (tenant_id, payer_party_id, bill_type, billing_plan_id, currency_code)
   ```
   * **Same 5 fields** &rarr; Purana `billing_account` reuse (chahe 50 policies jud jayein!).
   * **`bill_type`, `billing_plan_id`, ya `currency_code` badla** &rarr; Naya clean `billing_account` create!
2. **Plan-Type Mismatch Rokne ka Lock (Composite Foreign Key):**
   ```sql
   -- billing.billing_plan par:
   UNIQUE (billing_plan_id, bill_type)

   -- billing.billing_account par:
   FOREIGN KEY (billing_plan_id, bill_type)
       REFERENCES billing.billing_plan (billing_plan_id, bill_type)
   ```
   * Isse `direct` account par `agency` plan lagna **SQL level par 100% impossible** ho jata hai! (Plus UI filter + API `422` / Event `inbox_message = failed` guard).

### Doubt 3: `Parties` me Kiske Liye `billing_account` Banta Hai aur Kiske Liye Nahi?

| Party Role | `billing_account` Banega? | Hisab Kahan Chalta Hai? |
| :--- | :--- | :--- |
| **Insured** | **HAAN** (`direct`) | `Invoices`, `Payments`, `Dunning` |
| **Broker / MGA (as Agency)** | **SIRF Agency Bill me** (`agency`) | Direct Bill me Broker ka account nahi banta; use `Commission Earned` -> `Disbursements` (`AP`) milta hai. |
| **Carrier / Reinsurer** | **NAHI** | `Bordereaux` -> `Settlement Statements` -> `Disbursements` / `Receipts` |
| **Adjuster / Lawyer / Repair Shop** | **NAHI** | `External Obligations` -> `Disbursements` (`AP`) |
| **Premium Finance Co (IPF)** | **NAHI (alag nahi)** | Insured ke account par `premium_finance_agreement` se link hota hai. |

### Doubt 4: Broker Commission Frequency vs Carrier Settlement Statement
* **Broker Commission kab milta hai?** Har mahine muft nahi — sirf **New Policy**, **Mid-Term Endorsement (`+`)**, ya **Renewal** par (aur Cancel par **Clawback**).
* **Broker Payout vs Settlement:** Direct Bill par Broker ka payout **`Commission AP Disbursement`** hai; jabki **`Settlement Statement`** month-end par **MGA &harr; Carrier / Reinsurer** ka net hisab (`Gross Premium - Retained Comm - Paid Claims = Net Due`) hai.

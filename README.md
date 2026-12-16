# Ajay Krishnan - Financial Crime & AML/KYC Investigation Portfolio

## Investigation Portfolio Repositories

* **Primary Investigation Portfolio (On-Chain Sanctions Tracing & Fiat STR Case Studies):** [Ajay-Krishnan-Financial-Crime-AML-KYC-Investigation-Portfolio](https://github.com/ajaykrishnanswa-svg/Ajay-Krishnan-Financial-Crime-AML-KYC-Investigation-Portfolio)
* **AML & KYC Investigation Case Files:** [Aml-kyc-investigation-portfolio](https://github.com/ajaykrishnanswa-svg/Aml-kyc-investigation-portfolio)

**Focus Areas:** Customer Due Diligence (CDD) • Enhanced Due Diligence (EDD) • STR Operational Analysis • Open-Source (OSINT) • On-Chain Risk Tracing

**Location:** Pudukkottai, Tamil Nadu, India (Open to Global Remote Roles)

**Connect:** [LinkedIn Profile](https://www.linkedin.com/in/ajaykrishnan-swa-spans04) • [Email](mailto:ajaykrishnanswa@gmail.com)

> **Compliance & Data Disclaimer:** *All traditional banking and fiat case studies in this repository use synthetic, anonymized datasets modeled on FATF typologies and RBI KYC guidelines—no confidential customer or institutional records are disclosed. All blockchain investigations rely exclusively on publicly verifiable U.S. Treasury OFAC releases and public Ethereum ledger data.*

---

## Investigator Profile & Core Tooling

Financial Crime Compliance and KYC Specialist with 4+ years of banking and financial services experience in high-volume customer onboarding, credit/fraud risk assessment, and end-of-day transaction reconciliation (100+ daily profiles at 98% accuracy). Certified in **Operational Analysis of Suspicious Transaction Reports (STR)** and **Open-Source Intelligence (OSINT)** via the Basel Institute on Governance (Basel LEARN).

* **Investigative Methodologies:** End-to-End CDD/EDD, STR/SAR Narrative Drafting (5 Ws Framework), OSINT & Adverse Media Screening, UBO Tracing, Source of Funds (SoF) Verification, Multi-Hop On-Chain Tracing.
* **Regulatory & Typology Alignment:** FATF Recommendations, OFAC Sanctions Compliance, BSA/AMLD Principles, RBI KYC Master Directions, Structuring/Smurfing, Mule Networks, Layering & Shell Company Indicators.
* **Tools & Platforms:** Etherscan, U.S. Treasury OFAC SDN Search, ComplyAdvantage (Screening Workflows), CKYC Registries, Core Banking Systems (CBS).

---

## Portfolio Index

| Project | Investigation Domain | Key Skills Demonstrated | Status |
| :--- | :--- | :--- | :--- |
| **[Project A](#project-a-on-chain-sanctions--illicit-finance-investigation-ofac-sdn)** | Web3 / Crypto Sanctions Compliance | Etherscan Multi-Hop Tracing, OFAC SDN Verification, KYT Risk Tiering | Complete (Add Screenshots) |
| **[Project B](#project-b-fiat-banking-structuring--mule-account-investigation-str)** | Retail Banking / Fiat Transaction Monitoring | Account Velocity Analysis, SoF Mismatch, FIU STR Drafting | Complete |

---

## Project A: On-Chain Sanctions & Illicit Finance Investigation (OFAC SDN)

**Investigation Type:** Sanctions Exposure, Counterparty Tracing & Laundering Typology Analysis  
**Tools Used:** Etherscan (Ethereum Block Explorer), U.S. Treasury OFAC SDN List, Open-Source Intelligence (OSINT)

### 1. Executive Summary & Alert Trigger
* **Primary Target Wallet:** `0xaC4cC4B68ea24BbFAAC8fD127B67Ed445ACcCE22`
* **Associated Cluster Wallets (Same SDN Entry):**
  * `0x4F428c11Dc82388fa5136D636e613ad923Eb700B`
  * `0xf2235d55b2950a0b1317469d72d07ae65b2e27cb`
  * `0x32dA24Ca413F3E7B53145D4737e172C3bdF81e3e`
  * `0x038989cbb1710c72b9920dc4fa529158f463e72c`
* **Sanctions Authority:** U.S. Department of the Treasury — Office of Foreign Assets Control (OFAC)
* **Designation Date:** May 20, 2026
* **Designated Subject:** Armando de Jesus Ojeda Aviles (affiliated with the Sinaloa Cartel / CDS network)
* **Objective:** Execute a 1-hop and 2-hop forensic trace on Etherscan to map fund flows, evaluate asset composition (ETH vs. ERC-20 stablecoins), identify laundering typologies, and define screening controls for Virtual Asset Service Provider (VASP) compliance.

### 2. Investigative Workflow & Visual Evidence
1. **Entity & Label Verification (`Overview` Tab):** Queried `0xaC4cC4B68ea24BbFAAC8fD127B67Ed445ACcCE22` on Etherscan and verified the public `OFAC Sanctioned` warning tag against the May 20, 2026 U.S. Treasury SDN publication.
2. **Asset Composition (`Token Holdings` & `ERC-20 Token Txns`):** Analyzed native ETH gas funding alongside dollar-pegged ERC-20 stablecoin movements favored for low-volatility cross-border settlement.
3. **Hop & Velocity Mapping (`Transactions` Tab):** Traced inbound funding sources (1-hop upstream) and outbound distributions (1-hop and 2-hop downstream) across sibling cluster addresses.

> **[Upload Screenshot 1 Here: Etherscan Overview Page showing the OFAC Sanctioned warning banner]** <img width="1341" height="600" alt="Screenshot 2026-12-15 090635" src="https://github.com/user-attachments/assets/0197b35c-2130-4ce9-bc8d-baa28855efed" />
 
> **[Upload Screenshot 2 Here: Etherscan Transactions / ERC-20 Token Transfers tab]**<img width="1349" height="618" alt="Screenshot 2026-12-15 090737" src="https://github.com/user-attachments/assets/490ab73b-11c2-408f-a29c-0fd7f1b2088e" />


### 3. On-Chain Evidence & Hop Log

| Step / Hop | Direction | Timestamp (UTC) | Transaction Hash (`TxHash`) | From -> To | Asset & Value | Investigative Observation |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Hop 0 (Funding)** | **IN** | `Nov-08-2026 09:41:35 PM +UTC` | `0x042cf356074cdc1da45f332ab91d876f7f8d43f7eb3da8dbe1c1a0e23d44845a` | `0xB699fc59CC8632906dbb391b40c625E8C3777777` -> `0xaC4cC4B68ea24BbFAAC8fD127B67Ed445ACcCE22` | `[1-00267 ERC-20(UNPRICED)]` | Inbound transfer into OFAC-tagged address('0xaC4cC4B68ea24BbFAAC8fD127B67Ed445ACcCE22' from '0xB699fc59CC8632906dbb391b40c625E8C3777777';verified source counterparty and token contract on Etherscan. |
| **Hop 1 (Oubound Transfer)** | **OUT** | `Aug-04-2023 05:50:11 AM +UTC` | `0xe5d1ffee8f4f2948d737bc6332c676d315206e068f383dd8c7f37665b06bb5c3` | `0xaC4c...CE22` -> `0xA9D1e08C7793af67e9d92fe308d5697FB81d3E43` | `[1,785.85 USDC]` | Rapid outbound transfer consistent with pass-through layering. |
| **Hop 2 (Prior outbound match)** | **IN** | `Aug-03-2023 10:12:59 PM +UTC` | `0x0052b9c5022c1643784a2a343b62418a32c808ed840893e1075f05d05352a55c` | `0xf4440a99e792849A5634ad742136bf1f0C7902cc` -> `0xaC4cC4B68ea24BbFAAC8fD127B67Ed445ACcCE22` | `[1,785.85 USDC]` | Earlier inbound USDC transfer of matching '1785.85 USDC' from '0xf4440a99e792849A5634ad742136bf1f0C7902cc' into '0xaC4cC4B68ea24BbFAAC8fD127B67Ed445ACcCE22'at block '17837369',highlightning pass-through amount party. |

**Full Verification Hashes:**
* Hop 0: `0x042cf356074cdc1da45f332ab91d876f7f8d43f7eb3da8dbe1c1a0e23d44845a`
* Hop 1: `0xe5d1ffee8f4f2948d737bc6332c676d315206e068f383dd8c7f37665b06bb5c3`
* Hop 2: `0x0052b9c5022c1643784a2a343b62418a32c808ed840893e1075f05d05352a55c`

### 4. Red Flag Indicators & Compliance Decision Matrix

| Exposure Tier | Scenario Observed | Required Compliance Action |
| :--- | :--- | :--- |
| **Direct Exposure (0-Hop / 1-Hop)** | Customer wallet transacts directly with `0xaC4c...CE22` or any of the 4 sibling SDN addresses. | **Immediate Hard Block:** Freeze/reject transaction, restrict account, and escalate to MLRO for mandatory OFAC Blocking Report / FIU STR filing. |
| **Indirect Exposure (2-Hop)** | Customer wallet interacts with an intermediary address that transacted with the SDN cluster within 30 days. | **Enhanced Due Diligence (EDD) Hold:** Place temporary review hold, inspect intermediary counterparty history for mixing/structuring, and escalate if illicit nexus is confirmed. |
| **Historical Hit (Pre-Designation)** | Customer interacted with the cluster prior to May 20, 2026. | **Retrospective Lookback:** Perform 90-day account velocity audit, document findings in case log, and reassess Customer Risk Rating (CRR). |

* **Final Disposition:** **CONFIRMED SANCTIONS MATCH — HARD BLOCK & ESCALATE FOR REGULATORY FILING**

---

## Project B: Fiat Banking Structuring & Mule Account Investigation (STR)

**Investigation Type:** Transaction Monitoring Alert Triage, KYC/SoF Verification & STR Drafting  
**Methodology:** Basel LEARN Operational Analysis of STRs (5 Ws Framework) & FATF Money Laundering Typologies  
**Data Note:** *Synthetic case study modeled on retail banking and payment rail red flags.*

### 1. Alert Trigger & Customer KYC Profile
* **Subject Name:** Rajesh K. *(Synthetic Profile)* | **Account Type:** Retail Savings Account
* **Declared Occupation & Income:** Junior Logistics Coordinator — ₹30,000 / month (₹3.6 Lakhs / annum)
* **KYC Risk Rating at Onboarding:** Low Risk (Verified PAN, Aadhaar, and employer salary slip)
* **Alert Rule Triggered:** `TM-RULE-104: Rapid Velocity & Sub-Threshold Structuring` — Account received ₹4,65,000 across 10 inbound transfers within 5 days, with 96% wired out within 45 minutes of receipt.

### 2. Investigative Findings & Red Flags
* **Income vs. Activity Mismatch:** Total 5-day credit volume (₹4.65 Lakhs) exceeded 15x the customer's verified monthly salary, with no documented bonus, asset sale, or business registration.
* **Sub-Threshold Structuring (Smurfing):** 10 inbound transfers from 8 unrelated third-party individuals were consistently sized between ₹44,000 and ₹49,500—staying just below the ₹50,000 PAN/cash-equivalent reporting scrutiny threshold.
* **Pass-Through / Money Mule Behavior:** Funds were never retained for household expenses; within 30–45 minutes of each credit, consolidated amounts were transferred outward to two newly opened commercial accounts linked to high-risk gaming/shell merchants.

### 3. Sample Suspicious Transaction Report (STR) Narrative

> **Subject:** Suspected Pass-Through Money Mule & Structuring Activity — Account #XXXX-8841  
> **Review Period:** November 10, 2026 – November 15, 2026 | **Total Suspicious Volume:** ₹4,65,000  
>
> **Summary of Suspicion (Who, What, When, Where, Why, How):**  
> Between November 10 and November 15, 2026, Retail Savings Account #XXXX-8841, held by Rajesh K. (declared salaried employee earning ₹30,000/month), exhibited acute transactional velocity inconsistent with his KYC profile. During this 5-day window, the account received 10 inbound IMPS/UPI credits from 8 unrelated third-party remitters, each structured between ₹44,000 and ₹49,500 (aggregating ₹4,65,000). Within 45 minutes of each inbound credit, approximately 96% of the funds (₹4,46,400 total) were consolidated and transferred outward via NEFT/IMPS to two external beneficiary accounts with no apparent commercial or familial nexus to the account holder.  
>
> **Conclusion & Action Recommended:**  
> The pattern of sub-threshold inbound transfers from multiple unrelated senders followed by immediate outward consolidation aligns with **Smurfing/Structuring and Pass-Through Mule Account typologies**. Recommend immediate escalation to the Principal Officer / MLRO for **FIU-IND STR filing**, Enhanced Due Diligence (EDD) outreach, and account debit freeze pending Source of Funds verification.

* **Final Disposition:** **ESCALATED FOR STR FILING & ACCOUNT RESTRICTION**


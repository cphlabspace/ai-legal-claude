# Contract Review Report — EET Group ↔ Skriva / TIN PLUS Exclusive Purchasing Agreement

> ⚠️ **LEGAL DISCLAIMER:** This analysis is AI-generated and does not constitute legal advice. Always consult a licensed attorney before signing. **Review performed from EET Group's perspective.**

## Contract Safety Score: 64/100 — Grade: C (Caution)

The commercial terms are favourable to EET (no minimum purchase, exclusivity, 12-year defect tail, 120-day initial-order return, best-price guarantee, 6-month break clause). However, the document contains **four serious defects that affect EET directly**: (1) the named counterparty is not the same entity defined as "Supplier" — basic enforceability is broken; (2) the passive-sales restriction in Clause 10.4 likely falls outside the EU Vertical Block Exemption Regulation, creating antitrust enforcement risk and risking voidance of the exclusivity itself; (3) Clause 18.2 waives damages on early termination — that backfires on EET if the Supplier breaches; and (4) cross-reference numbering is broken throughout Sections 12, 17, 18, and 19, including in EET's surviving-obligations clause. Negotiate before signing.

---

## Executive Summary

EET has drafted a strongly buyer-favourable agreement. The economic asymmetry (exclusivity without purchase commitment, retroactive price protection, uncapped Supplier liability, 12-year defect tail, 6-month break clause, 120-day initial-order return) is largely fine for EET *if it is enforceable*. The problem is that several of these protections are weakened or undermined by drafting defects of EET's own making: a damages waiver that prevents EET from suing the Supplier for breach, broken cross-references in the survival and termination machinery, and a passive-sales restriction that risks engaging EU competition law. Add to this the unresolved party-identity issue (Skriva Stylus, London vs. TIN PLUS, Hong Kong) and the contract is not safely signable in current form.

**Recommendation: Hold signature. Fix the four high-risk defects below, then proceed.**

---

## Contract Details

| Field | Value |
|-------|-------|
| Contract Type | Exclusive Purchasing / Distribution Agreement (EET as buyer) |
| Counterparty | **Unresolved** — header names "Skriva Stylus" (London); definitions name "TIN PLUS CO., LIMITED" (Hong Kong) as Supplier |
| Effective Date | 1 March 2026 (signed 23 September 2025) |
| Term | 2 years; auto-continuing on 3 months' notice; 6-month break clause |
| Products | S-STYCASE-WHITE, S-STYCASE-BLUE (Apple-compatible stylus cases) |
| Territory | Europe, excluding UK and Ireland |
| Total Value | None specified — no minimum purchase commitment from EET |
| Governing Law | Danish law (CISG excluded); venue Copenhagen City Court |

---

## Risk Dashboard (from EET's perspective)

| Risk Level | Count | Clauses |
|------------|-------|---------|
| 🔴 High | 4 | Party identity defect; VBER / passive-sales restriction (10.4); damages waiver on early termination (18.2); cross-reference defects in survival/termination (Sections 12, 17, 18) |
| 🟡 Medium | 8 | EXW Incoterms (3.7); confidentiality marking requirement; no defined fill-rate / SLA / quality KPIs; €2M insurance vs. uncapped indemnity; bonus-calculation ambiguity (8.1.2); EET marketing obligations (7.1); no anti-bribery/sanctions specifics; no GDPR DPA |
| 🟢 Low / favourable to EET | 12 | Exclusivity (10), no minimum purchase, 12-year defect tail (13.3), uncapped Supplier liability incl. profit (13.1), uncapped indemnity (14.5–14.6, 15.2), 120-day initial-order return (5.1), best-price + retroactive price protection (6.1), 6-month break clause (17.7), set-off (6.7), EUR 1/unit labelling penalty (4.3), assignment to group (19.4), quarterly disclosure & 3-month EOL notice (1.3) |

---

## Clause-by-Clause Analysis

### 🔴 HIGH RISK — Must Fix Before Signing

#### 1. Party Identity Mismatch
- **What it says:** The header names *"Skriva Stylus, Office One, 1 Coldbath Square, Farringdon, London EC1R 5HL"* as the counterparty (with the after-tag "Skriva"). But the **definition** of "Supplier" reads *"TIN PLUS CO., LIMITED, FLAT/RM A, 9/F SILVERCORP INTERNATIONAL TOWER, 707-713 NATHAN ROAD, MONGKOK, KOWLOON, HONGKONG."* The body of the agreement uses the term "Supplier" throughout. The signature block reads "[Insert name] / [insert title]" — unfilled.
- **Why it's risky for EET:** EET cannot reliably enforce against either entity. A Danish court could find the contract void for uncertainty as to parties; alternatively, in litigation against TIN PLUS (HK), the HK entity argues it never signed (header named Skriva); against Skriva (UK), Skriva argues the term "Supplier" expressly defines the HK entity. Service of process across HK adds cost and time to any enforcement.
- **Recommended fix:** Choose one contracting entity. If TIN PLUS is the manufacturer and Skriva is the EU/UK sales arm, contract with **both**, jointly and severally liable, OR contract with one and obtain a parent/affiliate guarantee from the other. Update every defined-term reference and the signature block.

#### 2. Passive-Sales Restriction Likely Violates EU Competition Law (Clause 10.4)
- **What it says:** *"The Supplier will not work with parties outside the Territory if the Supplier knows or suspects that such party has the aim to import the Products into the Territory and thereby jeopardizes the intent of the Agreement…"*
- **Why it's risky for EET:** Under the **EU Vertical Block Exemption Regulation 2022/720** (and Article 101 TFEU), a supplier in an exclusive distribution arrangement may be restricted from making **active** sales into the exclusive territory, but must remain free to fulfil **unsolicited (passive) sales** from customers located there. The current wording prohibits the Supplier from working with *any* party outside the Territory if there is even a suspicion they will import — this captures passive sales and resellers' onward sales. That is a **hardcore restriction** that loses the VBER safe harbour. Consequences for EET: (i) the entire exclusivity is potentially void and unenforceable under Art. 101(2); (ii) the Commission and national competition authorities can fine **the buyer** (EET, as the principal in an exclusive distribution arrangement) up to 10% of group turnover; (iii) third-party damages claims under the Antitrust Damages Directive.
- **Recommended fix:** Replace 10.4 with: *"The Supplier shall not engage in **active** sales of the Products into the Territory, nor appoint distributors whose primary activity is the marketing of the Products into the Territory. Nothing in this Agreement restricts the Supplier or any of its customers from fulfilling unsolicited orders from customers located in the Territory."* Have Danish/EU competition counsel review.

#### 3. Damages Waiver on Early Termination Backfires (Clause 18.2)
- **What it says:** *"In the case of early termination… Neither Party may raise a claim against the other Party due to the termination/termination for breach of the Agreement, neither in the form of indemnification, damages etc."*
- **Why it's risky for EET:** This was presumably drafted to stop the Supplier suing EET when EET uses the 6-month break clause. But it is mutual and applies to **termination for breach** as well. Net effect: if the Supplier delivers defective products, breaches exclusivity, leaks confidential information, or fails to meet warranties, and EET terminates for cause, **EET is contractually barred from claiming damages or indemnification** flowing from the termination. This directly undermines the warranties (Clause 2), defect liability (13), product liability (14), IP indemnity (15), and confidentiality (16). It is internally inconsistent with Clause 12.4 and largely defeats the protective architecture of the contract.
- **Recommended fix:** Delete 18.2 in its entirety. Replace with: *"Termination of this Agreement is without prejudice to any rights, remedies, or claims that have accrued to either Party prior to or by reason of such termination. The provisions of Clauses [list] survive termination."* If EET wants to limit Supplier's claim arising solely from the use of the 6-month convenience right, scope the waiver narrowly to that single trigger.

#### 4. Cross-Reference Defects in Termination & Survival Machinery (Sections 12, 17, 18, 19)
- **What it says:** Several internal cross-references point to non-existent clauses:
  - Clause 12.2 references "Clause 13.1" (should be 12.1)
  - Clause 12.4 references "Clause 18" (Section 17 is termination; Section 18 is post-termination obligations)
  - Clause 17.1 references "Clause 18.4" and "Clause 18.5" — these don't exist; the breach termination grounds are 17.6(i)–(ii)
  - Clause 17.2 references "Clause 18.1" — should be 17.1
  - Clause 17.3 references "Clause 18.4" — should be 17.4
  - Clause 17.6 ("Irrespective of Clause 18.2") — should be 17.7 or similar
  - Clause 18.1 (survival) references "Clauses 2, 5.1-5.3, 14, 15, 16, 17 and 22" — Section 5 has no 5.2 or 5.3
  - Clauses 19.3–19.4 fall under heading "NOTICES BETWEEN THE PARTIES" but actually concern Assignment (the heading "Assignment" is jammed mid-sentence in 19.2)
- **Why it's risky for EET:** EET's surviving obligations clause (18.1) is the spine of post-termination protection — warranties, defect liability, product liability, IP indemnity, confidentiality. If a court finds the cross-references too defective to enforce, the Supplier could argue surviving obligations don't survive at all. The termination triggers (17.1) point to phantom clauses, undermining EET's right to terminate for breach or insolvency.
- **Recommended fix:** Full renumbering and cross-reference clean-up before signature. Re-number Section 17 / 18 consistently, restate Section 19 with separate headings for Notices and Assignment, and verify every internal reference. This is mechanical but essential.

---

### 🟡 MEDIUM RISK — Recommended Fixes

#### 5. EXW Incoterms (Clause 3.7)
EXW (Hong Kong) means risk of loss passes to EET at the Supplier's premises in Mongkok. **EET arranges export clearance, ocean/air freight, marine cargo insurance, EU import clearance, and inland transport.** For a small-volume stylus accessory, EET's logistics overhead is disproportionate. The 7-day damage-claim window mitigates only damage *visible on receipt*; transit losses are EET's. **Fix:** Move to **FCA Hong Kong** (Supplier handles export clearance) or **DAP EET warehouse** (Supplier bears transit risk). At minimum, require Supplier to be export-clearance party.

#### 6. Confidentiality Marking Requirement (Definitions)
Tangible Confidential Information must be marked "CONFIDENTIAL" or "PROPRIETARY" prior to disclosure. EET's commercial discussions, forecasts, and customer lists are often shared by email or in meetings — easily unmarked. **Fix:** Delete marking requirement, or add: *"Information that a reasonable person would understand to be confidential is also Confidential Information regardless of marking. Oral disclosures shall be confirmed in writing within 30 days to retain protection."*

#### 7. No Defined SLA / Fill Rate / Quality KPIs (Clauses 1.5, 13.4)
Clause 1.5 says Supplier shall ensure availability "in a quantity and quality which the Parties have agreed" — but no quantity, no SLA, no fill rate, no on-time-in-full target, no stockout penalty. Clause 13.4 says "Supplier confirms that the anticipated RMA rate is below 1%" — but no consequence if it exceeds 1%. **Fix:** Add a Service Level Exhibit with: (a) on-time delivery target (e.g. 95%), (b) fill rate (e.g. 98%), (c) RMA threshold (1%), each with liquidated damages or termination triggers, plus a quarterly business review. Without this, EET's "quantity and quality" commitment is unenforceable in practice.

#### 8. €2M Insurance vs. Uncapped Indemnity (Clause 14.7)
EET has secured uncapped indemnity for product liability, recall, and IP infringement, but Supplier's insurance is only €2M per event. Above €2M, EET relies on Supplier's balance sheet — and TIN PLUS / Skriva are small entities. **Fix:** Increase to **€5–10M per event with €10–20M aggregate** for product liability + general commercial; require the policy to name EET as additional insured; require certificate of insurance pre-shipment and on each renewal; require the insurer to give EET 30 days' notice of cancellation.

#### 9. Bonus Calculation Ambiguity (Clause 8.1.2)
*"The amount of the bonus earned will be calculated based on EET Group's total net purchases in the previous calendar year, **with a 2% bonus amount earned if the total net purchases are € 100,000.**"* The bolded phrase is ambiguous: is €100,000 a *threshold* (no bonus below), or is 2% always paid and €100,000 is illustrative? Drafting ambiguity is construed against the drafter — i.e. against EET. **Fix:** Restate as a clear table or formula. Suggested: *"A rebate of 2% of EET's total Net Purchases in each calendar year shall be paid by Supplier, regardless of volume."* Then delete the €100,000 reference.

#### 10. EET's Own Marketing Obligations Under-Defined (Clause 7.1)
EET commits to "best effort" marketing including a dedicated Product Manager (whose name is left as **"Firstname Lastname"** placeholder), access to 400 sales reps, website integration, brand promotion, etc. If EET fails to do these, the Supplier could argue material breach (especially after a no-volume year). **Fix:** Either (a) make all marketing efforts explicitly best-endeavours non-binding ("commercially reasonable, in EET's sole discretion"), or (b) fill in the Product Manager name and accept defined obligations. Don't sign with the placeholder.

#### 11. Anti-Bribery / Sanctions Specifics Missing
The Supply Chain Code of Conduct (21.5) lists "Corruption" and "Compliance with national and international sanctions" but only by reference. For a Hong Kong supplier, EET should require: explicit FCPA / UK Bribery Act / Danish anti-corruption representations; explicit EU sanctions reps (Russia, China dual-use, North Korea); audit and termination rights on sanctions breach; no gifts/payments to EET personnel. **Fix:** Add a stand-alone Anti-Bribery & Sanctions clause with reps, warranties, audit, and immediate termination right.

#### 12. No GDPR Data Processing Addendum
If product registration, app integrations, firmware updates, or warranty services involve any personal data of end-customers, EET (as EU controller) needs a DPA. None is provided. **Fix:** Add DPA as Exhibit if any personal data flows; otherwise, add a representation that no personal data will be processed.

---

### 🟢 LOW RISK — Standard or Favourable to EET

| Provision | Note |
|---|---|
| Exclusivity in Europe (Clause 10) | Favourable, subject to fixing 10.4 |
| No minimum purchase commitment | Favourable to EET |
| 12-year defect liability (13.3) | Strongly favourable; market-bracket would be 24 months |
| Uncapped liability incl. profit (13.1) | Strongly favourable |
| Uncapped indemnity (14.5–14.6) | Favourable, but check insurance coverage gap |
| 120-day initial-order return (5.1) | Strongly favourable |
| Best-price + retroactive price protection (6.1) | Strongly favourable |
| 6-month break clause (17.7) | Favourable |
| EET set-off rights (6.7) | Favourable |
| €1/unit labelling penalty (4.3) | Favourable; uncapped |
| Group-company assignment (19.4) | Favourable; one-way |
| Quarterly product-pipeline disclosure (1.3) | Favourable; commercially valuable |
| 3-month EOL notice (1.3) | Favourable |
| Resale-price freedom (6.2) | Standard and required for EU competition compliance |
| Confidentiality 5 years post-term (16.3) | Standard |
| Supply Chain CoC (21) | Reasonable |

---

## Missing Protections (from EET's perspective)

1. **Defined SLA / fill rate / on-time delivery KPIs** with liquidated damages.
2. **Minimum quality / RMA threshold** with consequence above 1%.
3. **Stand-alone anti-bribery & EU sanctions clause** for the HK supplier.
4. **GDPR DPA** if any personal data flows.
5. **Step-in rights** if Supplier becomes insolvent or fails to deliver — including the right to take over manufacturing IP/tooling for continuity (especially given exclusivity).
6. **Source-code / design-file escrow or back-up manufacturer** option for continuity of supply during the 2-year exclusivity.
7. **Higher insurance limits** with EET as additional insured; certificate of insurance.
8. **Audit right on bonus calculation** (currently Supplier calculates unilaterally).
9. **Anti-grey-market enforcement teeth** — what happens if Supplier breaches 10.3/10.4? With 18.2 in place, EET has no damages remedy.
10. **Confirmation of EU Authorised Representative** — under EU Market Surveillance Regulation 2019/1020, the manufacturer outside the EU must designate an Authorised Rep in the EU. If EET is the Importer of Record, EET takes on full manufacturer-equivalent obligations under the Blue Guide. Clarify allocation.
11. **Notices clause is incomplete** — only addresses, no method, no deemed-receipt rule, no email notice provision. Email address jammed mid-sentence in 19.2.
12. **Force-majeure cap / termination right** if FM lasts more than 2 months exists (12.3) but there is no mitigation duty on the affected party.
13. **Supplier IP grant for marketing** — EET must promote the Supplier's brand (7.1) but no licence to use trademarks/logos is granted.
14. **Tooling ownership** — if EET pays for tooling or moulds, who owns them? Not addressed.
15. **Exclusivity extension to affiliates** — does exclusivity bind Supplier's affiliates and group entities? Not addressed; could be circumvented by a sister company.

---

## Obligations & Deadlines (EET-side highlights)

| Obligation | Party | Deadline | EET impact if missed |
|---|---|---|---|
| Notify damaged Products | EET | 7 days from receipt | Lose right to credit note |
| Notify short / wrong delivery | EET | 24 hours from receipt | Lose right to credit |
| Issue PO after offer agreement | EET | After price/delivery agreed | — |
| Marketing efforts ("best effort") | EET | Continuous | Potential Supplier breach claim |
| Provide written instructions for packaging | EET | Pre-delivery | Supplier off the hook on packaging |
| Cure period before termination for breach | EET (giving) | 15 Business Days | Premature termination invalid |
| Termination notice (post-Agreed Term) | Either | 3 months, month-end | — |
| 6-month break clause | Either | After 6 months, 3 months' notice | — |
| Notify FM | Affected party | "Without undue delay" | Lose FM defence |

---

## Compliance Flags

- **EU Competition Law (TFEU Art. 101 / VBER 2022/720):** Clause 10.4 likely violates VBER passive-sales rules. **Highest legal risk for EET.** See Item 2 above.
- **EU Market Surveillance Regulation 2019/1020:** Goods imported from Hong Kong require an EU-established Authorised Representative or Importer with manufacturer-equivalent obligations. Confirm allocation; likely EET is the Importer.
- **EU Product Compliance:** Stylus cases — confirm whether the case contains active electronics. If passive, EMC Directive 2014/30/EU may not apply (do not over-declare CE). RoHS and WEEE apply if any electronic component. Ecodesign and packaging directives apply.
- **Dual-use (EU 821/2021):** Stylus cases are unlikely to be dual-use; the Exhibit 9 data field "If Dual-use then what no" is appropriate.
- **Conflict Minerals (EU 2017/821):** Likely out of scope for stylus cases; document a self-declaration.
- **GDPR:** No DPA. Add if any personal data flows.
- **EU sanctions / Hong Kong:** EU has tightened scrutiny on HK-origin goods (especially with China dual-use risks). Add explicit sanctions and end-use representations.

---

## Negotiation Priorities

1. **Resolve party identity** — pick one contracting entity (or both, jointly liable). Sign nothing until the signature block names a real legal person.
2. **Re-draft Clause 10.4** to comply with VBER passive-sales rules. Have Danish/EU competition counsel review the exclusivity architecture.
3. **Delete or narrowly scope Clause 18.2** — currently it bars EET from claiming damages on termination for breach.
4. **Full cross-reference clean-up** on Sections 12, 17, 18, 19 — mechanical fix but blocking.
5. **Move from EXW Hong Kong to FCA Hong Kong (or DAP EET)** — shift export clearance and transit risk to Supplier.
6. **Add SLA / fill-rate / RMA Exhibit** with measurable KPIs and liquidated damages.
7. **Increase insurance to €5–10M** with EET as additional insured and certificate provision.
8. **Fill in the Product Manager name** in 7.1 and qualify EET marketing obligations as "commercially reasonable, in EET's sole discretion."
9. **Restate Clause 8.1.2** to remove bonus-threshold ambiguity.
10. **Add anti-bribery + EU sanctions clause** specific to HK supplier.
11. **Add step-in / continuity rights** given exclusivity (back-up manufacturer, tooling escrow).
12. **Define EU Authorised Representative / Importer** allocation.
13. **Tighten confidentiality** — drop the marking requirement.
14. **Notices clause** — separate from Assignment, add email-deemed-served rule, fill in counterparty contact.

---

## Recommended Next Steps

1. [ ] **Hold signature.** The party-identity defect and the VBER issue must be resolved before execution.
2. [ ] **Internal:** confirm the intended counterparty (Skriva UK, TIN PLUS HK, or both with joint liability).
3. [ ] **External:** engage Danish / EU competition counsel for a 30-minute review of Clause 10.4 and the exclusivity architecture. This is the single highest-risk item for EET.
4. [ ] **External:** engage Danish corporate counsel to clean up cross-references in Sections 12, 17, 18, 19 and re-draft Clause 18.2.
5. [ ] **Internal:** product manager confirms the SKUs are passive (no electronics) and that CE/RoHS documentation exists; allocate EU Importer / Authorised Rep responsibility.
6. [ ] **Procurement:** add SLA / fill-rate / RMA Exhibit and bonus-formula clean-up; consider adding a minimum purchase clause if the Supplier insists on exclusivity protection in return — economically you may be able to win other concessions in exchange.
7. [ ] **Risk:** confirm Supplier insurance details and ask for €5–10M cover.
8. [ ] **Compliance:** add anti-bribery + EU sanctions clause; assess GDPR scope.
9. [ ] **Run `/legal negotiate` on this agreement** to generate concrete redline language for each priority above.
10. [ ] **Consult a licensed Danish attorney before signing.**

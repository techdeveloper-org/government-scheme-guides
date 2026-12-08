# 01 — Government-Scheme Citizen Guides (MUDRA / PMEGP / PM SVANidhi / CGTMSE)

| | |
|---|---|
| **Market** | India |
| **Tier** | 1 — but **build fourth**, not first |
| **Portfolio score** | **82 / 100** (rank 3 of 13) |
| **Reader** | First-time entrepreneurs, shopkeepers, Tier-2/3 aspirants, women entrepreneurs |
| **Price** | ₹249 Kindle · ₹999–1,499 "application kit" direct |
| **Production effort** | 100–140 founder-hours per title **[A]** — the highest in the portfolio |
| **Format** | Series of 5–8 titles, one per scheme, English + Hindi |
| **Status** | Phase 4. Biggest gap in the portfolio, worst founder-fit today |

> Evidence tags: **[S]** sourced · **[D]** directional · **[A]** our assumption. See the [playbook legend](https://github.com/techdeveloper-org/AI-Ebooks-India/blob/main/README.md#2-evidence-legend-read-this-before-trusting-any-number).

---

## 1. Problem statement

### 1.1 The situation

A 34-year-old running a two-person tailoring unit in Nashik hears that the government will lend him ₹5 lakh without collateral under MUDRA. He wants it. What happens next is the problem:

1. He searches. He finds the scheme's official page — a PDF written for bank officers, not borrowers.
2. He finds bank marketing pages that say "apply now" and explain nothing about eligibility.
3. He finds a dozen YouTube videos, half of them from agents who want a ₹15,000 "processing fee" to do what he could do himself.
4. He goes to a branch. He is told to come back with documents nobody listed for him.
5. He goes back twice more. Somewhere in there, he gives up — or he pays the agent.

**Between the scheme existing and the citizen receiving it, there is no readable, honest, end-to-end instruction manual.** That absence is the product.

### 1.2 Why the gap is real

The source research's strongest single finding is this one **[D, directionally strong]**:

- champions.gov.in alone lists **28+ MSME schemes**; PMEGP, MUDRA, PM SVANidhi, CGTMSE, Stand-Up India and PM Vishwakarma each touch millions of potential applicants.
- Authoritative content exists **only** as dense government PDFs (dcmsme.gov.in, champions.gov.in) or bank marketing pages.
- Kindle is close to empty. There is no consolidated, plain-language, regularly-updated citizen guide covering eligibility, documents, step-by-step application, and **why applications like yours get rejected**.
- Quora and community forums carry recurring, unanswered eligibility and process questions.

This is the highest demand–supply gap score in the entire thirteen-opportunity table, and it is deserved.

### 1.3 Quantified pain

| Dimension | Value | Tag |
|---|---|:--:|
| MSME schemes listed on champions.gov.in | 28+ | **[D]** |
| Udyam-registered enterprises (the addressable universe) | 7.83 crore (28 Feb 2026, PIB / Ministry of MSME) | **[S]** |
| Typical agent/consultant fee to "handle" an application | ₹5,000–₹25,000 | **[D — the number to validate first]** |
| Well-reviewed citizen guides on Kindle | Effectively zero | **[D]** |
| Existing supply format | Government PDF, bank landing page, agent | **[S]** |

### 1.4 Why the reader pays

The comparison is not "₹249 versus a free PDF". It is **"₹249 versus a ₹15,000 agent, or versus three wasted trips to a branch"**. When a book is priced at 1–2% of the alternative, price stops being the objection. Trust becomes the objection — which is exactly the objection this playbook is built to answer.

---

## 2. Why this is still unsolved

| Barrier | Detail |
|---|---|
| **The information is free, so nobody packages it** | Publishers assume you cannot sell what the government gives away. They are wrong — you are not selling the information, you are selling the *removal of confusion* and the *ordering of steps* |
| **The valuable half is undocumented** | Eligibility rules are written down. **Rejection reasons are not.** Which branch wants which extra paper, which officer reads which clause strictly, which state portal breaks in which quarter — none of that is in any PDF. It lives in the heads of people who have applied |
| **It goes stale fast** | Limits, subsidy percentages, portal flows and forms change. A guide written in 2024 is actively harmful in 2026. That churn scares off traditional publishers — and creates the annual repurchase cycle for us |
| **The agent economy prefers opacity** | There is an entire intermediary layer whose income depends on the applicant not knowing the process. They will not write this book |
| **Language** | The buyer reads Hindi, Marathi or Gujarati. Most self-publishers write English |

**The insight that decides the product:** the official information is a commodity — reprinting it well is table stakes, not a business. The **rejection-reason chapter is the entire moat**, and it cannot be generated. It has to be gathered.

---

## 3. Who buys (and who does not)

### Ideal reader
- First-time applicant, 25–45, running or starting a micro-enterprise
- Has a smartphone and a UPI ID, is comfortable buying a ₹249 e-book
- Has already tried once, or has been quoted an agent fee and is looking for an alternative
- Reads Hindi more comfortably than English

### Not the reader
- Anyone with a CA already managing their filings — they will ask the CA
- Large or formalised MSMEs with an existing banking relationship
- Readers looking for "how to get free government money" — the wrong expectation produces refunds and 1-star reviews. **Set expectations in the title and the description**

---

## 4. The AI solution

### 4.1 Core principle

> **AI restructures what is public. A human verifies what is true. Field research supplies what is not written down anywhere.**

Skip the third clause and you have produced a nicer-looking government PDF, which the market will correctly value at zero.

### 4.2 Production pipeline

```mermaid
flowchart TD
    S1["<b>1 · Corpus</b><br/>Scheme guidelines, circulars,<br/>bank SOPs, portal screens<br/><i>all dated and versioned</i>"] --> S2
    S2["<b>2 · Extract</b><br/>Eligibility matrix · documents ·<br/>subsidy % · limits · timelines ·<br/>forms · authorities"] --> S3
    S3["<b>3 · Field layer</b><br/><b>HUMAN.</b> Interview 10–15 applicants<br/>and 2–3 bank officers.<br/>Why do applications fail?"] --> S4
    S4["<b>4 · Structure</b><br/>Reader journey:<br/>Do I qualify? → What do I need? →<br/>How do I apply? → What goes wrong?"] --> S5
    S5["<b>5 · Draft</b><br/>Plain language, 8th-standard reading level,<br/>screenshots, worked example"] --> S6
    S6["<b>6 · Fact-check</b><br/>Every number, limit, form ID and URL<br/>re-verified against the dated corpus.<br/><b>No source line, no claim</b>"] --> S7
    S7["<b>7 · Hindi edition</b><br/>Translate → native review →<br/>localise examples"] --> S8
    S8["<b>8 · Publish + annual diff</b><br/>KDP · direct kit · changelog<br/>feeds the next edition"]

    S6 -.->|"claim fails verification"| S5
    S8 -.->|"next year"| S1
```

### 4.3 What AI does, and what it must not

| Stage | AI does | AI must **not** |
|---|---|---|
| Corpus | Ingest and OCR hundreds of pages of government PDFs across schemes and states | Assume a scraped page is current — every source gets a retrieval date |
| Extract | Build the eligibility matrix, document checklist and limits table from the source text | Infer a rule that is not written. An inferred eligibility criterion is the single worst failure mode of this product |
| Structure | Reorganise bureaucratic ordering into reader-decision ordering | Reorder in a way that drops a mandatory condition |
| Draft | Rewrite officialese into plain, unpatronising Hindi/English | Add reassurance the source does not support ("approval usually takes 15 days") |
| Fact-check | Re-verify every checkable claim against the dated corpus, produce a source line | Pass a claim that has no source |
| Translate | Produce the Hindi draft | Ship without native review — see [layer 02](02-vernacular-edition-layer.md) |
| **Field layer** | **Nothing.** Structure the interview guide, transcribe, cluster themes | **Generate a rejection reason it did not hear from a human** |

### 4.4 The five things that must never appear in this book

| Never | Why |
|---|---|
| An eligibility rule with no cited source and date | It sends a real person to a branch to be refused |
| An approval-time or success-rate estimate | You cannot know it, and stating it invites a refund demand |
| Any suggestion of guaranteed approval | Regulatory-adjacent and dishonest |
| A recommendation of a specific agent, DSA or consultant | Destroys the only reason the reader trusts you |
| A subsidy figure carried over from a previous edition unverified | The most likely place a stale number survives an update |

---

## 5. Product scope

### Title 1 (pilot) — one scheme only
Pick the scheme with the widest applicant base and clearest documentation. **MUDRA (Shishu/Kishore/Tarun)** is the default candidate.

- Chapter 1 — *Do I qualify?* A decision tree, not a paragraph
- Chapter 2 — *What documents, exactly?* Photographed and named, with the substitutes banks accept
- Chapter 3 — *Where to apply* — bank vs Jan Samarth vs the state portal, with the trade-offs
- Chapter 4 — *The form, field by field* — a filled worked example
- Chapter 5 — **"Why applications like yours get rejected"** — the field-research chapter. This is why the book exists
- Chapter 6 — *After you apply* — timelines, escalation, what to do about silence
- Appendix — every source with a retrieval date; a printable checklist

**Explicitly out of scope for title 1:** other schemes, state-specific variants, business-plan writing, all languages except English and Hindi.

### The series (titles 2–6)
PMEGP · PM SVANidhi · CGTMSE · Stand-Up India · PM Vishwakarma. **Roughly 60% of the structure and the pipeline is reused per title [A]** — chapters 1, 2, 4 and 6 are the same skeleton with different content.

### The direct-sale tier — ₹999–1,499
This is where the money is (see [README §10.3](https://github.com/techdeveloper-org/AI-Ebooks-India/blob/main/README.md#103-break-even-which-is-the-only-number-that-matters)):
- Fillable form templates and a document checklist
- A business-plan/project-report template banks actually accept
- Eligibility self-check spreadsheet
- Free update to the next annual edition
- A private WhatsApp/email channel for questions **(only if the founder can actually staff it — do not promise support you cannot give)**

---

## 6. Benefits

### To the reader
| Benefit | Detail |
|---|---|
| **Avoids the agent fee** | ₹5,000–25,000 **[D]** saved against a ₹249 book |
| **Avoids wasted trips** | The document chapter alone removes the most common cause of a second visit |
| **Knows before applying** | The decision tree tells them in ten minutes whether to bother |
| **Understands rejection** | The one chapter that exists nowhere else, in any format, in any language |
| **Reads it in Hindi** | The language they think in, not the language the PDF was written in |

### To the business
| Benefit | Detail |
|---|---|
| **Largest supply gap in the portfolio** | Score of 5 on the demand–supply dimension — nothing else scores 5 there |
| **Strongest freshness moat** | Rules change annually, so the 2027 edition sells to the 2026 buyer without a new customer |
| **Series economics** | 5–8 titles off one skeleton, and each new scheme is a new keyword surface on Amazon |
| **Vernacular multiplier** | Hindi, Marathi and Gujarati editions on the same content ([layer 02](02-vernacular-edition-layer.md)) |
| **Strategic bridge** | The reader *is* the MSME buyer for [SaaS product 04](../../AI-SaaS-India/services/04-msme-receivables-recovery-agent.md). The book earns the trust the SaaS monetises |

---

## 7. Economics

| Line | Title 1 | Titles 2–6 each | Note |
|---|---:|---:|---|
| Corpus + extraction (API) | ₹2,000–4,000 | ₹800–2,000 | Large PDF volume |
| **Field research** | **₹8,000–20,000** | ₹4,000–10,000 | Travel, calls, respondent time. **The line that makes the book worth buying** |
| Draft + fact-check (API) | ₹800–2,500 | ₹600–2,000 | |
| Human editing | ₹6,000–12,000 | ₹4,000–8,000 | |
| Hindi translation + native review | ₹4,000–9,000 | ₹4,000–9,000 | Per language |
| Cover + assets | ₹1,000–3,000 | ₹500–1,500 | |
| **Total cash** | **₹22,000–50,000** | **₹14,000–32,000** | **[A]** — the most expensive product in the portfolio |

**Break-even at ₹35,000 [A]:**

| Path | Per sale | Copies needed |
|---|---:|---:|
| Kindle only, ₹249 | ~₹170 | **~206** — hard |
| With ₹1,199 direct kit at a 5% attach rate | blended ~₹225 | **~156** |
| Direct kit alone | ~₹1,130 | **~31** |

**The verdict from this table:** this title does **not** work as a Kindle-only play. It works as a **₹249 book that sells a ₹1,199 application kit**, or it does not work at all. That is why it is sequenced after the direct channel has been proven by [product 07](07-global-role-specific-ai-playbooks.md).

---

## 8. Moat

```mermaid
flowchart LR
    A[Book published] --> B[Readers write in with<br/>their own rejection stories]
    B --> C[(Rejection-reason corpus:<br/>the thing no PDF contains)]
    C --> D[Next edition is<br/>materially better]
    D --> E[Reviews cite the<br/>rejection chapter]
    E --> A
    C --> F[Same corpus feeds<br/>the other 5 scheme titles]
```

**Three layers, in order of durability:**

1. **The rejection-reason corpus** — gathered, not generated. Compounds with every reader email. Genuinely uncopyable.
2. **The annual update discipline** — a competitor who publishes once is stale within twelve months. Ours is dated on the cover.
3. **The Hindi edition** — most self-publishers will not do the native-review work.

---

## 9. Go-to-market

| Motion | Detail |
|---|---|
| **YouTube in Hindi** | The single highest-value channel and the highest effort. The buyer searches "MUDRA loan kaise le" on YouTube *before* Amazon. One good video outperforms every other channel combined |
| **Free eligibility checker** | A one-page web tool: answer 8 questions, learn if you qualify. Ranks in search, needs no marketing, captures emails, and sells the book at the end |
| **MSME associations and district industry centres** | Warm, free, and the same channel the [SaaS playbook](../../AI-SaaS-India/README.md#10-go-to-market--india-specific-distribution) uses |
| **Amazon SEO in Hindi** | Hindi keyword slots are far less contested than English ones |
| **Positioning** | *"₹249, and you will know in ten minutes whether you qualify — before you pay anyone ₹15,000"* |

---

## 10. Risks and mitigations

| Risk | Severity | Mitigation |
|---|:--:|---|
| **Wrong eligibility rule published** | **Critical** | Fact-check layer with a dated source line per claim; never infer an unwritten rule; a visible "verified as of" date on every chapter |
| Guide goes stale after a scheme revision | High | Version on the cover; annual diff; free update for direct buyers; pull the listing rather than sell a stale edition |
| Reader expects guaranteed approval | High | Title, subtitle and description all state that this is a process guide, not an approval service. Manage it before the sale, not in the refund queue |
| Field research is skipped for speed | High | Then do not publish. Without chapter 5 this is a repackaged PDF, and it will be reviewed as one |
| Machine-translated Hindi reads badly | Medium | Native review is a hard gate ([layer 02](02-vernacular-edition-layer.md)) |
| Agents attack the listing with fake reviews | Medium | Build the YouTube channel so the book is not dependent on Amazon's ranking alone |
| Copyright on government material | Low | Government scheme documents are generally reproducible; still restate rather than paste, and keep a source manifest |

---

## 11. Validation plan and kill criteria

### Before writing (2 weeks)
1. Search Amazon.in for each candidate scheme name in English *and* Hindi. Record title count, dates, ratings. **Confirm the gap by hand — the source itself flags that Amazon.in does not expose exact title counts and its India assessments are directional.**
2. Ship the free eligibility checker for **one** scheme. Measure signups.
3. Talk to 10 people who have applied. **Two questions only:** what went wrong, and what would you have paid to avoid it?
4. Get a real number on the agent fee. The entire pricing argument rests on it.

### Gates
| Gate | Threshold | If missed |
|---|---|---|
| Pre-write | Free checker → 150+ emails in 21 days | Under 50 → the channel is wrong. Test YouTube before writing a word |
| Post-launch | 100 copies + 10 reviews at 4.0★+ in 90 days | Under 40 → the cover, title or Hindi metadata is wrong, not the topic |
| Direct tier | 20+ kit sales in 90 days | Under 5 → the ₹249 buyer does not upgrade; this becomes a low-margin volume play and should be deprioritised |

### Kill criteria
- Cannot get 10 real applicant interviews → **do not write this book.** Without chapter 5 it has no reason to exist.
- Any review reports a factually wrong eligibility rule → pull the listing, fix, re-issue. Never let it stand.
- Two scheme titles live, under ₹30,000 combined revenue at month 6 → the series does not work; stop at two.

---

## 12. Build plan (once Phase 4 is reached)

| Week | Deliverable |
|:--:|---|
| 1 | Free eligibility checker live; email capture running |
| 2 | Corpus assembled and dated for one scheme; extraction matrix built |
| 3–4 | **Field research.** 10–15 applicant interviews, 2–3 officers if reachable |
| 5 | Outline; rejection-reason chapter drafted first — it is the spine |
| 6–7 | Full draft |
| 8 | Fact-check pass; every claim gets a source line and a date |
| 9 | Human edit; screenshots; worked example |
| 10 | Hindi translation + native review |
| 11 | Direct kit assembled (templates, checklist, spreadsheet) |
| 12 | Publish both editions; Hindi YouTube video live on the same day |

---

## 13. Reuse from the Knowledge Production Core

| Module | Built by | Reused here |
|---|---|:--:|
| Source corpus builder | 04 | ✅ heavily — same statutory ingestion |
| Fact-check layer | 04 | ✅ **critically** — this is why 04 ships first |
| Outline engine | 03 | ✅ |
| Vernacular layer | 02 | ✅ |
| Publishing adapter | 03 | ✅ |
| Update engine | 04 | ✅ |
| **Field-research protocol** | **built here** | Reusable by 01's sibling titles |

---

*Related: [Playbook README](https://github.com/techdeveloper-org/AI-Ebooks-India/blob/main/README.md) · [02 — Vernacular Layer](02-vernacular-edition-layer.md) · [04 — Freelancer GST/ITR](04-freelancer-gst-itr-guides.md) · [SaaS 04 — Receivables Agent](../../AI-SaaS-India/services/04-msme-receivables-recovery-agent.md)*

# IuraNovit

[Castellano](README.md) · **English**

**An AI platform for law firms in Argentina. In production.**
[iuranovit.ar](https://iuranovit.ar)

> IuraNovit's source code is private. This repository presents the product, its architecture and its design decisions, without code.

Its assistant is called **Clara**: it talks with the lawyer, reads their case files, searches statutes and case law, and drafts filings ready to review and sign. The model drafts; the system verifies every citation, every statutory article and every date before the answer reaches the lawyer.

### Video: a pension calculation, from judgment to filing

https://github.com/user-attachments/assets/f035f8b6-d425-4015-ae95-e2f029020b50

<p>
<img src="https://github.com/user-attachments/assets/bd9d1cfe-cd6f-41ee-88e0-90ca5372e2da" width="24%" alt="Criteria read from the judgment, each with its citation">
<img src="https://github.com/user-attachments/assets/d489173a-34d6-4650-9315-6cf84033ddf4" width="24%" alt="Reading the ANSES benefit statement">
<img src="https://github.com/user-attachments/assets/c9f3d97c-58c5-4594-a52e-6a3a1a6dfc5a" width="24%" alt="Calculation result">
<img src="https://github.com/user-attachments/assets/29e29734-1222-4f82-9d89-f367fa9542a1" width="24%" alt="Filing that submits the calculation">
</p>

<sub>Simulation with fictitious data, interface in Spanish. Left to right: criteria from the judgment with their citation, reading of the ANSES benefit statement, result, and the filing that submits the calculation.</sub>

### Video: court orders from the ruling, with the order transcribed

https://github.com/user-attachments/assets/08bada9c-00bd-4bf6-974a-c832ac87c606

<p>
<img src="https://github.com/user-attachments/assets/db506be2-3715-4487-acbe-87f77b907372" width="24%" alt="The ruling that orders the attachment">
<img src="https://github.com/user-attachments/assets/b88b13e0-f904-40cf-822d-d119bf4bda5c" width="24%" alt="The request to Clara">
<img src="https://github.com/user-attachments/assets/cee7ea4d-3f03-46d0-a4fa-e08102cd837a" width="24%" alt="Clara reports which orders it drafted and what is missing">
<img src="https://github.com/user-attachments/assets/6c33f77c-4b9d-4cea-8bfa-fd66292b330e" width="24%" alt="Order to the Real Estate Registry">
</p>

<sub>Simulation with fictitious data, interface in Spanish. Left to right: the ruling that orders the attachment, the request to Clara, the three court orders with what is still missing, and the order to the Real Estate Registry with the relevant part of the ruling transcribed.</sub>

---

## By the numbers

| | | Date |
|---|---|---|
| Court decisions in the corpus | **82,205** | 2026-12-04 |
| Statutes loaded, article by article | **120** (14,239 articles) | 2026-12-03 |
| Clara's tools | **40** | 2026-12-04 |
| Court filing types | **25**, plus complaints, contracts (14 types), court orders, certified copies and enforcement-proceeding documents | 2026-12-04 |
| Automated tests | **7,280** on the server and about **1,330** on the frontend | 2026-12-04 |
| Court portals integrated | **2** (PJN and MEV) | 2026-12-04 |

Decisions come from five official public sources: the JUBA database of the Buenos Aires Supreme Court, SAIJ, the Buenos Aires Supreme Court portal, the National Supreme Court, and the Mar del Plata Court of Appeals. They are counted as distinct decisions, not as indexed chunks.

---

## What it does

### Clara, the assistant
- Answers legal questions by reading the official text of the law and real court decisions, and cites every source with a link to open it.
- Works on the case: when the lawyer pins a case file to the conversation, Clara knows its docket entries, court orders and what each party filed.
- Reads the documents the lawyer attaches: PDF, Word, spreadsheets, photos and scans. If it cannot read a page, it says so.
- Drafts, edits and saves filings, complaints, contracts and court orders from the conversation.
- Learns the firm's style from the templates the lawyer asks it to save, and applies the criteria the lawyer corrects.

### Drafting
- **Court filings:** 25 types, including answers to complaints, appeals, appellate briefs, extraordinary appeals, injunctions, incidental motions, fee petitions, amparo actions and formal demand letters. Each one comes with the lawyer's heading, the proper form of address and the procedural code for the case's jurisdiction, provincial or federal.
- **Complaints:** through a guided form or from the chat, with strategies by area of law. The data the lawyer enters (parties, witnesses, evidence, timeline) is copied verbatim: it is never regenerated.
- **Batch complaints:** from a spreadsheet, up to eight identical complaints in a single operation, one per row.
- **Enforcement proceedings:** checks the enforceable instrument against statutory requirements, and drafts the payment order and attachment orders.
- **Court orders** (oficios) drafted from the ruling that orders them, transcribing it faithfully; **certified copies** of rulings; **contracts** of fourteen types.
- A Word-style document editor with version history and Word download.

### Law and case law
- Search for court decisions by topic, area of law and court, with a link to the original decision when the source publishes one.
- Official text of the main national and Buenos Aires province statutes, article by article, with their annexes, plus the annotated Civil and Commercial Code.
- Statutes update themselves every three months, reloading only those that changed.

### Case files, deadlines and calendar
- Nightly sync with the National Judiciary portal (PJN) and the Buenos Aires Province Virtual Docket (MEV).
- A dashboard of new docket entries, reading of every new court order, full case history, PDF export of the case file and a search across the whole caseload.
- Procedural deadlines in court business days, using the judicial calendar. A deadline is proposed only if it comes from reading the order that sets it, and the lawyer confirms it before it is recorded.
- Daily email digest, a log and calendar per case, and case management with client, opposing party, documents and strategy.

### Calculations
- **Social security (pension) adjustments:** initial benefit, indexation and back pay with interest. The system reads the judgment and proposes the criteria and statute of limitations with their citation; the lawyer confirms them. It produces the filing that submits the calculation, with Excel and PDF annexes.
- **Labor calculations:** severance under the Employment Contract Law, and adjustment of awards under the Buenos Aires Supreme Court's «Barrios» ruling or the lending rate.

### Account, billing and integrations
- Monthly subscription plans paid through MercadoPago, with a free trial.
- Preparation of the electronic invoice, which the lawyer reviews and issues personally.
- Optional Google Drive and Gmail connection to pull evidence and emails for a case.

---

## Architecture

```mermaid
flowchart TB
    A["Lawyer (browser)"] --> UI["Web app · React<br/>chat, Word-style editor, cases, deadlines, calculations"]
    UI --> S["Application server · Java / Spring Boot"]

    subgraph S_INT["Application server"]
        direction TB
        AUTH["Authentication and per-firm isolation"]
        ORQ["Clara orchestrator<br/>40 tools + verification checks"]
        DOM["Domain engines<br/>filings, complaints, deadlines, calculations"]
        JOBS["Scheduled jobs<br/>sync, alerts, updates"]
        PAY["Payments"]
        FAC["Invoicing"]
    end

    S --- S_INT
    ORQ --> LLM["Language models · Claude<br/>+ embedding model"]
    JOBS --> PORT["PJN · MEV"]
    JOBS --> SRC["Public sources of<br/>case law and statutes"]
    PAY <--> MP["MercadoPago"]
    FAC --> ARCA["ARCA (tax authority)"]
    S_INT -. optional .-> G["Lawyer's Google Drive and Gmail"]
    S_INT --> DB[("PostgreSQL + vector search<br/>firm operations and legal corpus")]
```

- **One engine per calculation.** The UI and Clara use the same engine: a calculation run from the chat and one run from the form give the same result.
- **Hybrid search.** Semantic similarity combined with full-text search, with both rankings fused.
- **Model per task.** The most capable model for legal reasoning and drafting; a lightweight one for titles and summaries.
- **Security.** Every query is scoped to the firm; the session lives in a cookie JavaScript cannot read; requests are rate-limited; court-portal credentials are stored encrypted; uploads are validated by their actual content, not only their extension.
- **Scheduled jobs** run on Argentine time, with a lock that prevents two instances from doing the same work at once.

---

## Design principles

### 1. The model drafts, the system verifies

An instruction in the prompt works almost always, and when it fails it gives no warning. So every answer goes through checks written in code before it reaches the lawyer.

```mermaid
sequenceDiagram
    actor L as Lawyer
    participant C as Clara orchestrator
    participant M as Language model
    participant T as Tools
    participant V as Verification

    L->>C: Question (+ documents or pinned case)
    C->>C: Builds context: case, documents, firm criteria and templates
    C->>M: Request with context
    loop While the model requests tools
        M->>C: Requests a tool
        C->>T: Runs it (and fetches on its own any data another tool depends on)
        T-->>C: Result
        C->>M: Returns the result
    end
    M-->>C: Draft answer
    C->>V: Verifies the draft
    Note over V: Every cited article is read against the statute<br/>Every quoted sentence, against its decision<br/>Dates nobody provided are flagged<br/>Any claim of «saved» that was not saved is removed
    V-->>C: Verified answer
    C-->>L: Answer with linked sources and documents to open
```

The case-law checks are described in detail in the technical note **Verifiable citations** (Spanish): the model can refer to a decision only by a number, and it is the code that builds the actual citation from what the search really returned.

### 2. Client data is copied, never generated

In batch complaints, the complaint is drafted once as a template, with a placeholder for each data point. The model never sees the client's data, so it cannot rewrite it.

```mermaid
flowchart LR
    P["Lawyer's spreadsheet"] --> R["Clara maps each column<br/>and proposes the batch"]
    R --> OK{"Lawyer<br/>confirms?"}
    OK -- no --> R
    OK -- yes --> MAT["The model drafts ONE template<br/>with placeholders: {plaintiff}, {amount}…"]
    MAT --> FILL["The system fills each row<br/>with its data, without the model"]
    FILL --> CHK["Per-complaint check:<br/>all its data present · none from another row<br/>· no empty placeholder · no duplicate row"]
    CHK --> OUT["Up to 8 complaints in Word"]
```

The same rule applies to a single complaint: identifying data is copied from what the lawyer entered, and anything missing is flagged for completion, never invented.

### 3. Never claim something is absent without having checked

```mermaid
flowchart TB
    N["Every night: the system walks the lawyer's<br/>caseload on PJN and MEV"] --> NOV["Fetches new entries from<br/>the last business days"]
    NOV --> READ{"Could it read<br/>the order?"}
    READ -- yes --> AN["Reads what the court decided and,<br/>if it sets a deadline, how many days and from when"]
    AN --> DL["Proposes the deadline · the lawyer confirms"]
    READ -- no --> NR["The entry still comes in,<br/>flagged «could not be read»"]
    DL --> MAIL["Morning email"]
    NR --> MAIL
    MAIL --> SEP["Read and unread are kept apart:<br/>never «no deadline» for an order nobody read"]
```

If a portal fails, the system alerts the team the same day.

### 4. Nothing leaves the firm without the lawyer

No tool sends, issues or schedules anything on its own. Clara prepares the email, the invoice or the hearing; the lawyer reviews and confirms.

### 5. A corpus that does not infer what the source does not say

- The court, date and area of law of each decision are read from the publication. If the source does not report them, they are not inferred.
- A statute is admitted only if its article count matches across three independent sources.
- The firm's own filings are anonymized before ingestion, and any chunk containing personal identifiers is rejected.
- Every load is idempotent: running it twice gives the same result as running it once.

### 6. Charge only what was confirmed

A subscription is created in MercadoPago only with a confirmed price. Payment notifications are received with a verified signature and processed in two stages; a daily reconciliation compares state with MercadoPago, and each customer keeps their agreed price even if the list price changes.

---

## Clara's 40 tools

Each tool is a concrete system action the model can request; the system runs it and returns the result.

<details>
<summary>See the full list</summary>

**Law and case law**
1. Search statutes: the official text of an article, or which article governs a topic.
2. Search case law: real decisions from the corpus.

**The case and the firm**
3. Find case · 4. Register case · 5. Edit case
6. Check case file: what happened in a synced case.
7. Case filings: what the parties filed and what the court decided.
8. Import case file from the portal.
9. Add note to case · 10. Read case log

**Deadlines and calendar**
11. Compute deadline, without saving anything.
12. Record deadline · 13. List deadlines
14. Prepare calendar entry: a hearing or meeting ready for the lawyer to schedule.

**Analysis and strategy**
15. Analyze case: admissibility, disputed issues and prerequisites before filing.
16. Analyze new entry and suggest a filing.
17. Analyze case file and draft the filing.

**Drafting**
18. Generate filing (including formal demand letters) · 19. Edit filing
20. Generate complaint
21. Prepare complaint batch · 22. Generate complaint batch
23. Generate contract · 24. Generate court order · 25. Generate certified copy
26. Draft enforcement documents · 27. Check enforceable instrument
28. Generate pension-calculation filing, with annexes.
29. Attach annex · 30. Save firm template

**Calculations and spreadsheets**
31. Compute severance
32. Compute «Barrios» adjustment
33. Update labor award at the lending rate
34. Query spreadsheet · 35. Prepare spreadsheet

**Email, Drive and invoicing** (when the firm connected its Google account or enabled invoicing)
36. Pull evidence from Drive · 37. Read the case's evidence
38. Search the case's emails · 39. Prepare email
40. Prepare electronic invoice

</details>

---

## Stack

Java 17 · Spring Boot · PostgreSQL with vector search · React · TypeScript · Claude (Anthropic) · MercadoPago · ARCA

---

## Status

**In production:** Clara with its 40 tools and verification checks; the case-law and statute corpus; filings, complaints, batch complaints, contracts, court orders, certified copies and enforcement proceedings; PJN and MEV sync; deadlines and alerts; pension and labor calculations; plans, billing and free trial; open public sign-up.

**Coming next:** electronic invoice issuing (built, in certification); a second batch of national statutes that would bring the total to 222; streaming responses; in-app guided onboarding; tailoring Clara to each firm's practice.

---

## Author

**Luciano Barili**, lawyer and software developer. Thirteen years of practice at a law firm, from paralegal to partner, and software development since 2022. Co-founder and developer of IuraNovit.

[LinkedIn](https://www.linkedin.com/in/lucianobarili/) · [iuranovit.ar](https://iuranovit.ar)

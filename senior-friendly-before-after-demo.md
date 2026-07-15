# Senior-Friendly UI Generator Skill — Before/After Validation Demo

**Case study: IRS Topic No. 652 — Notice of Underreported Income (CP2000)**

This document demonstrates that the [Senior-Friendly UI Generator Skill](./senior-friendly-ui-generator-skill.md) is not a static principle document but a reusable UX framework: given a real, live government interface, it can audit the screen against evidence-based criteria and generate a concrete, senior-friendly redesign direction — without oversimplifying the product or stereotyping its users.

---

## 1. Input Scenario

**The interface:** The IRS "Topic no. 652, Notice of underreported income – CP2000" page (irs.gov). This is the official page a taxpayer lands on after receiving a CP2000 notice — a letter proposing changes to their tax return because income reported by employers or banks doesn't match what they filed.

**The user moment:** A CP2000 notice is one of the most stressful pieces of mail an older adult can receive. It looks like a bill from the IRS (it isn't), it involves money and potential penalties, it has a hard 30-day response deadline, and the response options (agree, disagree, amend) each have different consequences. The stakes are exactly the ones the skill was built for: **high-stakes task, sensitive personal data, low tolerance for confusion or error.**

**Why this is a fair test:** The page is not badly designed by article standards — it is accurate, complete, and legally careful. The problem is that it is written and structured as a *reference article* when the user's actual need is a *guided task*: "The IRS says I owe money. What do I do, by when, and how do I not make it worse?"

---

## 2. Before UI Audit

Findings are drawn from the skill's Audit Checklist, with evidence from the actual screen.

### Readability

- The core instructions live in long, unbroken paragraphs. The "If you agree" path alone is a single ~10-line paragraph mixing signature requirements, interest accrual rules, payment options, installment agreements, and user fees — at least six distinct decisions compressed into one text block.
- Critical conditions are buried mid-sentence in parentheses: *"(we require both spouses' signatures if you filed married filing jointly)"* appears twice, inline, inside dense paragraphs.
- Line lengths run roughly 90–110 characters across the wide content column, well past comfortable scanning width.
- Jargon appears before plain language: "Automated Underreporter (AUR) function," "Statutory Notice of Deficiency," "Form 1040-X" — all introduced without a one-line translation.

### Navigation Clarity

- The left sidebar lists 14 items organized by IRS internal structure ("Tax topics," "Appeals," "FOIA"-adjacent categories), not by user task. None of them answer "what do I do about this letter?"
- The actual actions — upload a response, pay online, request an installment plan, file an amended return — exist only as small inline text links scattered through paragraphs. The page has **no primary action** anywhere.
- The footer presents ~35 additional links with near-equal visual weight, several of which ("IRS Notices and Letters," "Identity Theft") partially duplicate sidebar destinations.

### Cognitive Load

- To act correctly, the reader must hold a branching decision tree in their head: *agree → sign → pay now or wait or installment plan; disagree → signed statement + documentation; correct but incomplete → amended return with "CP2000" written on top.* Nothing in the layout externalizes this structure.
- The user must carry information across the page: the deadline (30 days, 60 if abroad) appears in the second-to-last section, far from the instructions it governs.
- Interest accrual rules require the reader to reason about time and money simultaneously ("interest continues to accrue until paid… payment within 30 days will stop additional interest") with no summary or example.

### Touch Target Clarity

- Every interactive element is an inline text link at body-text size — targets far below the 44×44px minimum, embedded inside paragraphs where a mis-tap selects text instead.
- Adjacent language links in the header ("English | Español | 中文…") and the dense footer link columns are tightly packed with minimal spacing.

### Trust and Privacy Reassurance

- The page asks users to submit signed statements, financial documentation, and payments — and says nothing about how that data is protected, who reviews it, or what "using our IRS Document Upload Tool" actually involves.
- The single most important reassurance on the whole page — *"The CP2000 isn't a bill"* — is buried mid-paragraph in the first text block rather than surfaced as the page's opening message.
- The consequence of inaction ("we'll send you a Statutory Notice of Deficiency") is stated in one unexplained line: an alarming legal term with no plain-language meaning and no described recovery path.

### Help Access

- There is no visible help path on the page itself. The phone number is "on the notice" — a different physical document the user may not have at hand.
- The richest help resource offered is a YouTube video link in the final paragraph, below roughly 900 words of text.
- No guided walkthrough, no callback option, no "not sure which option applies to you?" path — despite the interview finding that uncertainty in high-stakes tasks drives users toward assisted, human support.

### Error Prevention

- The three response paths (agree / disagree / amend) have different requirements, but the page provides no mechanism — checklist, chooser, or review step — to confirm the user has picked the right path and included everything required.
- Failure modes are described only after the fact: missing spousal signature, missing documentation, or a late response each silently invalidate the user's effort, and the page offers no "before you send" verification.
- The lost-envelope contingency ("If you've lost the envelope…") is handled in a mid-paragraph aside rather than a recoverable, findable state.

### Visual Hierarchy

- The page has one H1, a single H2 ("Responding to the notice:"), and then flat, undifferentiated paragraphs. The agree/disagree/amend branches — the actual structure of the user's decision — are typographically nearly invisible (inline bold only).
- The deadline, the "not a bill" reassurance, and the primary action are the three most important elements for this user, and none of the three is visually prominent.
- Reading order follows legal completeness, not task order: what the notice *is* → what it *contains* → how to respond → the deadline. A task-first order would be nearly the reverse.

---

## 3. Applied Principles

Mapping the audit findings to the skill's core principles:

| Skill principle | Audit findings it addresses |
|---|---|
| **Readability** | Dense multi-decision paragraphs; critical conditions hidden in parentheses; 90–110 character line lengths; jargon before plain language |
| **Simplicity** | No single primary action; ~35 equal-weight footer links; three response paths compressed into prose instead of separated into one decision per view |
| **Accessibility** | Inline-link-only interactions; sub-44px targets; tightly packed link clusters; no in-page text-size or display adjustments |
| **Clear Guidance** | No step indicators; deadline separated from the instructions it governs; consequences ("Statutory Notice of Deficiency") stated without explanation; next step never explicitly named |
| **Error Prevention** | No path chooser, requirement checklist, or review step; signature/documentation failure modes discoverable only after rejection |
| **Trust & Privacy** | No privacy reassurance at the point where users are told to upload sensitive documents; "isn't a bill" reassurance buried; unexplained legal consequence language |
| **Help and Support** | No visible help path; phone number lives on a separate paper document; video help buried at page bottom; no route to guided or human assistance |
| **Validate & Encourage** | No confirmation model — the page never tells users how they'll know their response was received, or what happens next after they act |

Two further skill principles inform the redesign even where the audit surfaced no direct violation: **Personalization** (the page treats a first-time recipient and a tax professional identically) and **Minimize Gestures** (the redesign replaces precision inline-link hunting with large, spaced, button-based actions).

---

## 4. After UI Specification

A senior-friendly redesign of the same screen — same institution, same legal content, same capabilities. Nothing is removed; friction is removed. The visual language remains calm, credible, and unmistakably a government service.

### Screen purpose

One job: help a CP2000 recipient understand the notice and start the correct response before their deadline.

### Proposed structure (top to bottom)

**1. Page title and reassurance header**
- H1: **"Respond to your CP2000 notice"** — named after the user's task, not the IRS topic number (the number stays in a subtitle for findability: "Also known as Topic 652 – Notice of underreported income").
- Directly beneath, a plain-language reassurance block, visually distinct but not alarming:
  > **This notice is not a bill.** It means the income reported to the IRS by your employer or bank doesn't match your tax return. You have options, and this page walks you through them.

**2. Deadline callout**
- A bordered callout near the top, before any instructions:
  > **Respond within 30 days of the date on your notice** (60 days if you live outside the United States). The date is printed at the top of page 1 of your notice. Responding on time stops additional interest from building up.
- Paired with a supporting line: "Need more time or lost your notice? See *Get help* below." — the error state is acknowledged, not hidden.

**3. Task-based decision block — the heart of the redesign**
- A single question as an H2: **"Do you agree with the changes the IRS is proposing?"**
- Three large, equally structured selection cards (full-width on mobile, min. 72px tall, ≥24px spacing):
  - **"Yes, I agree"** → *Sign and return the Response form. If you filed jointly, both spouses sign. Then choose how to pay.*
  - **"No, I disagree"** → *Tell the IRS why, with a signed statement and any documents that support you.*
  - **"The notice is right, but I have more to report"** → *File an amended return (Form 1040-X) and write "CP2000" at the top.*
- Each card opens a short guided path (progressive disclosure) with a visible step indicator — e.g., *"Step 1 of 3: Sign your Response form"* — so each screen carries exactly one decision.
- Within the "agree" path, payment options (pay now online, wait for the bill, monthly installment plan) become three labeled sub-choices with one-line consequence notes ("Paying within 30 days stops additional interest"), replacing the ten-line paragraph.

**4. Primary action**
- One dominant, consistently placed button per view: **"Start my response"** (≥44px tall, high-contrast, specific label — never "Continue" or "OK").
- Secondary actions ("Download the Response form," "Read the full notice explanation") rendered as visibly subordinate outline buttons.

**5. Send-with-confidence checklist (error prevention)**
- Before the submission step, a review screen restates the user's chosen path and lists its requirements as checkable items: *Response form signed · Both spouses signed (joint returns) · Supporting documents attached (if you disagree).*
- Missing items block nothing but produce a specific, blame-free inline prompt: *"It looks like the second signature is missing. Joint returns need both spouses' signatures before the IRS can process your response."*

**6. Privacy reassurance at the point of entry**
- Immediately beside the upload action:
  > **Your documents go directly to the IRS through a secure, encrypted connection.** They are used only to review your CP2000 response. You'll get a confirmation you can save or print.
- This satisfies the skill rule that reassurance appears *at the point of data entry*, not only in a linked policy.

**7. Visible help panel — persistent, not buried**
- A "Get help" panel visible alongside the task (sidebar on desktop, anchored section on mobile):
  - **Call the number on your notice** — with a plain explanation of what to have ready, and the note that the number is on page 1 of the letter.
  - **Lost your notice?** A recoverable path: how to get the details another way, instead of a mid-paragraph aside.
  - **Watch a short walkthrough** — the existing IRS video, promoted from a bottom-of-page footnote to a first-class help option.
  - **Authorize someone to help you** — the existing authorization option, surfaced in plain language ("You can allow a family member or tax professional to speak to the IRS for you").

**8. "What happens next" — explicit next-step signposting**
- A closing section that resolves the ambiguity the original page leaves open:
  > **After you respond:** The IRS will review your response and send you a letter with the outcome. If you don't respond by the deadline, the IRS will send a *Statutory Notice of Deficiency* — a formal letter that starts the assessment process. **Even then, you still have options**, including appeal rights. Responding now is the simplest path.
- The alarming legal term is kept (accuracy preserved) but explained, and paired with a recovery message rather than left as an unexplained threat.

### Typography and accessibility improvements

- Body text 18px, line height 1.5+, content column capped near 70 characters per line.
- Heading hierarchy expanded from 2 levels to a real structure: page task (H1) → decision question (H2) → paths and steps (H3) — so the branch structure is visible in the layout, not just in prose.
- All actions become buttons or full-card targets ≥44×44px with ≥8px spacing; no action exists only as an inline text link.
- Meaning never carried by color alone: the deadline callout pairs color with an icon and the word "Deadline"; validation states pair color with text.
- In-page text-size control in the header; layout verified at 200% text scaling; full keyboard operability with visible focus states; semantic landmarks and ARIA-labeled step indicators for screen readers.
- Existing strengths preserved: breadcrumb trail, multilingual options (promoted to a clearer position), and full legal completeness of content.

### Interaction and error states

- **Default:** one primary action per view, visually dominant, consistent position.
- **Focus:** 2px high-contrast focus ring on all interactive elements; card selection operable by keyboard.
- **Inline validation:** confirms correct completion positively ("Signature added ✓") as well as flagging gaps.
- **Error:** specific, blame-free, instructive — *"The IRS needs your supporting documents to consider your disagreement. You can attach photos or PDFs here."* Never "Invalid input."
- **Progress preservation:** a started response can be saved and resumed; an error never clears completed fields.
- **Confirmation:** after submission — *"Your response was sent to the IRS on July 2, 2026. Confirmation number: ####. The IRS will reply by mail, usually within 8 weeks. Save or print this page for your records."* A durable record, per Validate & Encourage.

---

## 5. Before / After Comparison Table

| Before issue | Senior-friendly change | UX principle applied |
|---|---|---|
| Core instructions compressed into ~10-line paragraphs mixing six decisions | Content restructured into one decision per view with short, front-loaded sentences | Readability, Simplicity |
| "The CP2000 isn't a bill" buried mid-paragraph | Promoted to a prominent reassurance block directly under the page title | Readability, Trust & Privacy |
| 30/60-day deadline located near the bottom, far from the instructions it governs | Deadline callout at the top, with plain explanation of where to find the date and why responding early helps | Clear Guidance |
| Agree / disagree / amend paths hidden as inline bold text inside prose | Three large, structured selection cards under one plain question: "Do you agree with the proposed changes?" | Simplicity, Clear Guidance |
| No primary action anywhere; all actions are small inline text links | One dominant "Start my response" button per view; all actions ≥44×44px | Minimize Gestures, Simplicity |
| Spousal-signature requirement hidden in parentheses; failures discovered only after rejection | "Send with confidence" review checklist that names each requirement before submission | Error Prevention |
| No privacy information where users are told to upload sensitive documents | Encryption and data-use reassurance placed directly beside the upload action | Trust & Privacy |
| Help = a phone number on a separate paper document and a video link below ~900 words | Persistent "Get help" panel: phone guidance, lost-notice recovery, walkthrough video, authorize-a-helper option | Help and Support |
| "Statutory Notice of Deficiency" stated as an unexplained one-line consequence | Term kept for accuracy but explained in plain language, paired with "you still have options" recovery framing | Clear Guidance, Validate & Encourage |
| No confirmation model — users can't know their response was received or what happens next | Explicit confirmation state with confirmation number, expected timeline, and printable record | Validate & Encourage |
| Sidebar and footer organized by IRS internal structure (~14 + ~35 links) | Navigation demoted below the task; links regrouped by user task; duplicates consolidated | Simplicity, Navigation clarity |
| Jargon ("AUR function," "Form 1040-X") introduced without translation | Plain language first, official term retained in parentheses for findability and accuracy | Readability, Clear Guidance |

---

## 6. Figma Make Prompt

```text
Create a professional UX portfolio case-study section titled
"Senior-Friendly UI Generator Skill — Validation Demo: IRS CP2000 Notice Page."

This is a public-service UX case study. The visual style must be clean,
credible, and portfolio-ready: a calm neutral palette (off-white background,
deep navy and slate text, one restrained accent color for annotations),
generous whitespace, and a clear typographic hierarchy using a highly
legible sans-serif (e.g., Public Sans or Source Sans). It must NOT look
like a healthcare ad, a startup landing page, or anything childish —
this is government-service design work by a UX professional.

Layout: a wide three-column comparison band with a full-width footer band.

LEFT COLUMN — "Before: IRS Topic 652 (CP2000)"
- A framed screenshot placeholder of the original IRS page, slightly
  desaturated.
- 4–5 numbered red-line audit annotations pointing into the screenshot:
  (1) "Critical instructions in dense 10-line paragraphs"
  (2) "No primary action — only small inline text links"
  (3) "30-day deadline buried near the bottom of the page"
  (4) "No privacy reassurance at the document-upload step"
  (5) "Help = a phone number printed on a separate paper letter"
- Column header tag: "AUDIT" in small caps.

MIDDLE COLUMN — "The Skill Applied"
- A vertical stack of 8 compact principle chips, styled like a design-system
  spec, each with a short label: Readability · Simplicity · Accessibility ·
  Clear Guidance · Error Prevention · Trust & Privacy · Help & Support ·
  Validate & Encourage.
- Thin connector lines flow from the left column's annotations through the
  relevant principle chips to the right column's redesign highlights,
  showing that every change is traceable to an audited issue and a principle.
- Column header tag: "FRAMEWORK" in small caps.

RIGHT COLUMN — "After: Task-Based Redesign"
- A high-fidelity mockup of the redesigned page on a desktop frame:
  - H1 "Respond to your CP2000 notice" with a reassurance banner:
    "This notice is not a bill."
  - A bordered deadline callout: "Respond within 30 days of the date
    on your notice."
  - Three large selection cards under the question "Do you agree with
    the changes the IRS is proposing?" — "Yes, I agree," "No, I disagree,"
    "The notice is right, but I have more to report."
  - One dominant primary button: "Start my response."
  - A visible "Get help" side panel with phone, walkthrough video, and
    "authorize someone to help you" entries.
  - A small privacy reassurance line with a lock icon near an upload area.
- Typography inside the mockup: 18px body equivalent, strong heading
  hierarchy, 44px+ buttons, generous spacing. Keep the IRS-like
  institutional credibility — navy header band, official seal placeholder.
- Column header tag: "REDESIGN" in small caps.

BOTTOM BAND — "What changed and why"
- A horizontal strip with 4 concise change cards, each in the format
  issue → change → principle:
  (1) "Buried deadline → top-of-page callout → Clear Guidance"
  (2) "Prose decision tree → three task cards → Simplicity"
  (3) "No upload reassurance → privacy note at point of entry → Trust & Privacy"
  (4) "Unexplained legal threat → explained consequence + recovery path →
      Validate & Encourage"
- End the band with a single takeaway line in larger italic type:
  "Nothing was removed. Friction was."

Annotation style throughout: thin lines, small-caps labels, numbered
markers — the visual language of a professional design audit, not
marketing callouts.
```

---

## 7. Portfolio Explanation

**What this demo proves about the skill.**

Most design-principles documents stop at intent: a list of good ideas that a reader must interpret and apply on their own. This demo shows the Senior-Friendly UI Generator Skill operating as a *working instrument*. Given nothing but a screenshot of a live IRS page, the skill's audit checklist produced specific, evidence-based findings (a deadline positioned after the instructions it governs; an upload flow with no privacy reassurance; a decision tree flattened into prose). Its principles then converted each finding into a concrete design decision, and its output template structured the result into a specification a designer or AI design tool can execute directly.

Three qualities of the redesign are worth noting for portfolio review:

**Nothing was dumbed down.** Every capability of the original page survives — all three response paths, the installment agreement, the amended-return route, the authorization option, even the Statutory Notice of Deficiency. The redesign changes *when* and *how* users encounter this material, not *whether* they can access it.

**No one was stereotyped.** There are no oversized cartoon icons, no condescending copy, no "designed for seniors" aesthetic. The redesign assumes a capable adult completing a high-stakes task — and its improvements (a visible deadline, a real primary action, a pre-submission checklist) would measurably help a 35-year-old just as much as a 75-year-old.

**Every change is traceable.** Each design decision maps back through a named principle to a documented research finding — privacy hesitation, navigation friction, function gaps, and the need for human support. That traceability is what makes the skill auditable by a team, repeatable across products, and usable inside AI-assisted design workflows.

---

## 8. Final Takeaway

A government page can be complete, accurate, and legally careful — and still fail the person it was written for. The CP2000 page contains every fact a taxpayer needs; it just delivers them as an article when the user needs a guided task with a visible deadline, one clear question, and a way to ask for help.

The Senior-Friendly UI Generator Skill closed that gap systematically: audit → principles → specification, with every change traceable to evidence. That is the difference between a principle document and a reusable UX framework.

> **Senior-friendly UX is not about making products simpler for one group. It is about making essential digital services clearer, safer, and more usable for everyone.**

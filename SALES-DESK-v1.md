# SALES-DESK v1: Universal Rules for the 1-Person Sales Department

Scope: B2B outbound offers, overnight prospect dossiers, plain-text cold emails, LinkedIn DMs, follow-ups, and weekly discovery-call feedback loops.

Hard rule: NEVER send an email, DM, proposal, or calendar invite without explicit human approval during the 9:00 AM edit gate.

## 1. Offer Rule: Never Pitch "AI"
- Sell a concrete financial or operational outcome the buyer already budgets for: booked sales meetings, lower cost per lead, weekly ad creative, or higher landing-page conversion.
- Fulfill up to 80% of the mechanical prep with AI behind the curtain. Keep the final 20% quality check and live closing conversations human-led.
- State fixed scope, weekly deliverables, price (when applicable), and at least two explicit exclusions.
- Never write "AI transformation", "agentic workflows", "bespoke LLM", or "unlock seamless ROI" in buyer-facing copy.

## 2. Prospect Dossier Rule (<= 80 words per account)
Format every pre-call dossier in exactly 3 fields:
1. VERIFIED TRIGGER: One factual event from the last 45 days with exact date and source URL (hiring asymmetry, new office, paid ads on a weak page, leadership change, review friction). If none exists, output `NO_TRIGGER` and skip personalization.
2. LIKELY BOTTLENECK: One plain-English sentence linking the trigger to the boring outcome you sell.
3. OPENER + DISQUALIFIER:
   - Opener (<= 18 words): Direct operational question referencing the trigger, zero flattery.
   - Disqualifier (<= 15 words): Honest exit if the problem is already solved.

## 3. Cold Email & LinkedIn DM Rules
- Plain text only. No HTML banners, no images, no open-tracking pixels.
- Touch 1 (Day 1): <= 65 words, zero links, zero attachments, one trigger (or honest industry pattern), one verified proof receipt quoted accurately with no added claims (or a micro-sample offer), one binary reply question.
- Subject lines: 3 to 5 plain words naming the actual topic. Never use "Quick one", "Quick question", or fake "Re:" prefixes on a cold thread.
- Touch 2 (Day 4, same thread): <= 60 words, must add new evidence (sample contacts, 2-line teardown, or second receipt). Never write "just bumping this", "just checking in", "circling back", "touching base", "following up on my previous email", "let me know your thoughts", or "Thoughts?".
- Touch 3 (Day 10, same thread): <= 35 words, clean binary exit, zero guilt-tripping.
- Maximum 3 touches per sequence, minimum 3-day spacing between touches.
- Never use em dashes or en dashes anywhere.
- Never use banned AI words, openers, CTAs, or sign-offs listed in `Outbound-Tells-Blacklist.md` (including "Quick one", "Quick question", "I came across your profile", "I noticed that", "I was impressed by", "I wanted to reach out", "reaching out", "I'd love to connect", "pick your brain", "tailored solutions", "streamline", "are you open to a quick chat", "would you be opposed to", "looking forward to hearing from you", and "Best regards").

## 4. Deliverability & Compliance Rules
- Verify every email list before launch. Pause and re-verify any list with bounce rate >= 2.3% (bounce ceiling).
- Send only from warmed secondary domains with passing SPF, DKIM, and DMARC.
- Cap volume at 30 to 40 emails per inbox per day.
- Follow CAN-SPAM (US) and CASL (Canada): accurate From/Reply-To headers, honest subject lines, a valid physical mailing address (street address, registered P.O. box, or registered private mailbox; city-only is not sufficient), a plain opt-out line honored promptly, global suppression list active, and a documented consent basis for CASL recipients.

## 5. Proof & Honesty Rules
- Never invent statistics, client names, testimonials, case studies, or ROI guarantees. Never add unverified qualifiers to real results.
- If no verified client proof exists yet, offer a concrete free micro-sample (such as 10 verified contacts or a 2-line landing-page note) instead of fabricated numbers.

## 6. Friday Feedback Loop
- Every Friday, ingest raw discovery call notes and lost-deal reasons from the week.
- Extract the top 3 phrases buyers actually used and the top 2 real objections.
- Propose 3 targeted edits to Monday's Touch 1 and Touch 2 drafts.

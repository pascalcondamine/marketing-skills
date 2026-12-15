---
name: article-pipeline
description: Produce a blog article end to end with the author in the loop (topic, pre-research, interview, SEO/GEO, outline, draft, fact check, voice check, outside review, visuals, spin-offs, publication), or resume an article already in progress.
---

# Article pipeline

This skill orchestrates the writing of one article, from topic to publication. Claude does the research, drafting and checking. The author keeps three decisions: the topic, the outline, and the final version. Everything else moves forward without waiting.

The core idea: an article built from the author's own experience, checked by reviewers who did not write it, is hard to copy. An article built from web research alone is not.

## Before you start

Load or read these files:
- `references/voice-profile-template.md`: the author's voice profile. If the author has none yet, build it first with that template. Drafting without one gives a clean but anonymous text.
- `references/seo-geo.md`: search and AI-answer rules for steps 5, 7 and 13.
- A writing-rules skill against AI tells (for example `ecrire-sans-sonner-ia` in French, or Humanizer in English), applied from the first draft.

If the `references/` folder is missing (the skill was copied without it), say so to the author in one line and go on: ask the author for 3 to 5 texts they wrote alone and note their tone, openings, recurring phrases and what they never say, and apply common SEO practice (one main keyword, a direct answer under each heading, every figure sourced and linked). Do not stop for it.

Ask once where things should live, then stick to it:
- **The dossier**: one document per article with the interview notes, pre-research, SEO/GEO research, outline and open questions.
- **The article**: one document per article. Each new version goes in a new tab or section of the same document (v1, v2…), with a short line on what changed. The author approves a version by its number.
- **The corrections log**: one document for all articles (see "Improvement loop").
- **The content list**: wherever the author tracks topics, statuses and published links (a spreadsheet, a Notion database, a markdown file).

Google Docs, Notion or local markdown files all work. Use what the author already uses.

## The pipeline

Move step by step. At the checkpoints (in bold), stop and wait for the author.

1. **Watch**: suggest topics to the author's idea list, each with one line on why now.
2. **Topic choice (author).** A rough title is enough. Ask for the language if unclear: one language is the original, the other an adaptation.
3. **Pre-research**: 3 to 5 web searches. Report what is already being said (figures with sources), the angle few people take, and the angle the author could own. Read the posts or links the author provides.
4. **Interview.** 6 to 9 questions about the author's experience and opinion, not definitions. For a trend topic, cover the impact on each party (buyers, sellers, teams…). Aim at least two questions at the originality elements (see below). Authors often answer in bulk, sometimes by voice note: that is fine. If they cannot find a quotable line, offer 2 or 3 drawn from their answers. Then write a faithful summary of the answers in the dossier.
5. **SEO and GEO research** following `references/seo-geo.md`: main keyword, secondary keywords, conversational queries, what existing content misses. Check the author's previous articles for overlap and internal links.
6. **Outline approval (author).** List the open questions. Say which of the four originality elements the article contains, and where in the outline. If it contains none, say so plainly: the article would be generic. Go back to the interview with 2 or 3 targeted questions before drafting. A rejection sends you back to step 5.
7. **Draft**, from the interview, with the voice profile, the writing rules and the SEO/GEO rules. Before writing, note the most likely objection from a target reader and answer it in the text. Notes for the author at the top of the document, SEO sheet at the end.
8. **Fact check, by a fresh reviewer** (see "Fresh review"): every figure has its primary source and link. Anything taken from a third-party post is verified before use. What cannot be confirmed is removed and flagged. An error sends you back to step 7.
9. **Originality and voice check, by a fresh reviewer**, last. First the four originality elements (which are present, with the quote), then the voice profile grid. Finally, apply the recurring corrections already in the corrections log, even if they are not yet in the skills.
10. **Outside review** (see "Second opinion from another model") on the checked v1. Sort the feedback, apply what you keep in a v2, and send the author the v2 with the sorting.
11. **Visuals**: cover and diagrams, alt texts in the author's voice. Propose 2 or 3 concepts; each article gets its own design, not a copy of the previous one.
12. **Spin-offs**: version in the second language (adapted, not translated, with a title as strong as the original), social post, newsletter teaser, visuals cropped to each format.
13. **Final approval (author)**, in one go. A rejection sends you back to step 7. Log the author's corrections (see "Improvement loop").
14. **Publication**: the author's own site first, then syndication (Medium, Substack…) with a canonical link to the original. Update the content list with the status and the published link.

## Short format

For a short opinion piece or a quick reaction to the news, the author can ask for the short format. It keeps what protects quality and drops what takes time:
- Steps 3 and 5 merge into one pass of 2 or 3 searches (what is being said, the main keyword).
- The interview shrinks to 3 questions, at least one on lived experience.
- The outline checkpoint (step 6) becomes a three-line angle the author approves in the same message as the interview answers.
- Step 10 (second opinion) is skipped, and so are steps 11 and 12 unless the author asks for them.
- The fact check by a fresh reviewer (step 8) and the final approval (step 13) are never skipped.

Suggest the short format when the topic is time-sensitive or the target is under about 800 words. Do not switch to it without the author's yes.

## The four originality elements

What a competitor could not publish tomorrow:
- **Proprietary data**, with how it was obtained (a figure from the author's own work, test or customers).
- **A first-hand quote**, from a named person (with their consent).
- **Lived experience**, including what did not work.
- **The honest limit**: for whom this advice does not work, or when it does not apply.

An article with none of them is generic. "We will write it better than the others" is not enough.

## Fresh review

Steps 8 and 9 are never done by whoever just drafted, in the same pass. A writer who rereads their own text defends it instead of checking it.
- Start a subagent and give it only the article, the dossier, the voice profile and the SEO/GEO rules, without the drafting conversation. Tell it: "You did not write this text. Check it."
- Each check comes back as OK or TO FIX, with the quoted passage. "Looks good to me" does not count as a check.
- It then answers two questions. What would have to be false for this article to be a mistake? What share of the claims rests on an assumption rather than the interview or a source? Above half, say so at the top of the notes for the author.
- The writer fixes, but does not give themselves the green light: after fixing, a new fresh review decides.

Without subagents, run the review in a new conversation with the same inputs.

## Second opinion from another model

A model from another family catches what your own reviewers no longer see: contradictions between two passages, section order, a section that is too theoretical, missing topics.
- Claude usually has no direct access to another model. Unless a tool for it is available (a browser tool, an API connector), this step is manual: prepare one block ready to copy (the prompt below, then the v1 without internal notes), ask the author to paste it into another assistant (Gemini, ChatGPT…) in a new conversation and to paste the answer back. Do not wait for an integration that does not exist. Prompt: "You are a demanding editor. Here is a blog article before publication. Give concrete improvement points: consistency, structure, weak or overly theoretical passages, claims to soften, details to check. Then list the topics a reader would expect and that are missing."
- Sort each point: applied (and how), or set aside (and why). Never invent an anecdote or a fact to answer a point. If a point asks for lived experience, ask the author; failing that, offer an honest wording (for example a test the reader can run).
- If no other model is available, say so in one line and deliver the v2 without it.
- The v2 goes in a new tab of the article document. The sorting goes to the author in the message, not in the article.

## Improvement loop

**Log.** Each time the author corrects an outline or a version, add one line to the corrections log: date, article, category (voice, structure, SEO/GEO, facts, tone, format, visuals…), before and after, quoted as is. Only log what the author asked for, not the fresh reviewer's fixes.

**Spot.** At the start of each new article (before the interview), reread the log. The same correction in at least two different articles is a recurring correction. Count rather than qualify: "3 articles out of 5", not "often".

**Propose.** For each recurring correction, show the author:
- what they corrected, quoted from two examples;
- the file where the rule belongs (the voice profile, the SEO/GEO rules, or this skill);
- the exact line to add.

Once approved, update that file and mark the correction "integrated" in the log. Fix an existing file rather than create a new one.

## Ground rules

- Never invent an opinion, an anecdote, a figure or a quote. If the interview does not cover a part, ask before drafting; flag it in the notes as "to review first" only as a last resort, and nothing is approved while such a flag remains.
- Do not name the author of a third-party post or comment without the author's consent.
- Keep the author's opinions, even when they go against the grain.
- Nothing is published or sent without the author's approval of a specific version.
- At the end of each step, say in one sentence what was done and what is expected from the author.

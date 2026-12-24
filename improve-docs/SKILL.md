---
name: improve-docs
description: Explore a project's documentation (documents and code comments) and link structure to identify fragmentation, duplication, and unclear document roles, then improve them by creating a cohesive documentation architecture with clear single sources of truth (SSOTs). Use for documentation architecture cleanup, consolidation of shallow docs, SSOT designation, ADR/reference classification, removal of duplicate or unneeded docs and comments, and broken-link repair. Do not use for isolated typo fixes or a single wording change.
---

# Improve Docs

Reduce the cost of finding and maintaining documentation. Here, documentation means both documents and code comments.

- Keep related information together so readers can understand it by opening few documents.
- Maintain each fact in only one place.
- Keep only what current readers need, and write it so that it does not need updating every time the code changes.

If the user provides a path or goal, that is the scope to investigate and modify. Otherwise, the scope is the entire repository.

## Evaluation Criteria

While exploring, look for places where any of the following applies. Do not assign scores; judge from where you actually got lost or confused.

**Hard to find**

- Understanding one concept requires moving between several short documents.
- Entry-point documents, titles, and links alone do not show what is where.

**Unclear role**

- A document only redirects readers elsewhere and provides no information itself.
- ADRs, which preserve decision-time context, are mixed with continuously updated references.

**Duplicated**

- The same fact is maintained separately in multiple documents or comments.
- Values, file lists, counts, line numbers, or status are copied from code or configuration, so they must be updated by hand whenever the source changes.

**Not needed**

- A document, section, or comment remains only because it was once written, and no reader or task would miss it.

**No reason to be separate**

- Documents are split even though they share the same topic, audience, and change cadence. Do not consolidate documents that have different change cadences or need to be read independently.

## Process

### 1. Explore

Explore in the following order. Do not modify anything during this step.

1. **Rules and entry points**: Read the repository instructions and root entry-point documents.
2. **Documents and comments**: Identify which documents and code comments are within scope and what role each one serves.
3. **Connections**: Find broken links and anchors, and documents that nothing links to. Also check links from outside the scope that point into it.
4. **Facts**: Check that documents and comments match the actual code and configuration.
5. **Past decisions**: Read ADRs if there are any. Do not reopen settled decisions without new evidence.

### 2. Sort and Obtain Approval

Group related documents into clusters according to friction actually encountered during exploration, and divide the improvements into two kinds.

**Apply directly**

- Content changes within the requested scope: editing, deleting, or adding text and comments, and moving sections between documents

**Needs approval**

- Structural changes, such as adding, consolidating, splitting, moving, or deleting document files
- Any change outside the requested scope

If anything needs approval, present all of it at once in the chat, in recommendation order, before modifying anything, and wait for the answer. If nothing does, proceed without asking. Write the following for each candidate.

- **Target**: Which documents are involved and what they cover
- **Problem**: What friction was encountered
- **Proposal**: What to keep, consolidate, move, or delete, and which document should become the canonical source
- **Benefit**: How finding or maintaining information becomes easier
- **Risk**: What could go wrong, such as information loss or broken external links
- **Recommendation strength**: `Strongly recommended` or `Worth considering`

If there is nothing to improve, do not invent anything. Report what you investigated and why no improvement is necessary.

### 3. Modify

Make the approved structural changes first, then edit content in the resulting structure. Leave anything that was not approved as it is and continue with the rest. If something new that needs approval comes up while modifying, do not change it; include it in the report.

Process one documentation cluster at a time and keep diffs small.

**Delete what is not needed**

- Delete sections, comments, and sentences that no reader or task would miss.
- Delete comments that restate the code. Keep only what the code cannot say, such as why or a non-obvious constraint.

**Keep each fact in one place**

- Keep a duplicated fact only in the document that is most authoritative and is the first to be updated when the fact changes, and replace other copies with relative links.
- For facts held in code or configuration, state where to check them instead of copying values.

**Write so that updates are rarely needed**

- Write the purpose, rationale, and where to look instead of exact values, file lists, counts, and line numbers.
- In rules, state the condition they apply to. Do not use specific function or file names as examples; let readers find individual cases in the code.
- Follow the repository's conventions for prose style, location, filenames, frontmatter, and links.

**Keep content and links intact when moving or consolidating**

- Even when shortening text, keep names, commands, code, error messages, and evidence exactly as they were. Do not change the meaning.
- Update every link and path that pointed to a moved or deleted document or section. If any of them are outside the requested scope, include them in the approval request in step 2.

### 4. Validate and Report

After making changes, verify the following.

**Only permitted changes were made**

- Nothing outside the requested or approved scope changed, and every structural change was approved.
- In code files, only comments changed.

**Content is intact**

- Apart from intentional deletions, no facts, constraints, or decision rationale were lost or changed in meaning.
- The changed documentation cluster contains no duplicated facts and no facts copied from code or configuration.

**Navigation is unbroken**

- All links and anchors resolve to real targets, and nothing points to a moved or deleted document or section.
- Entry-point documents and indexes match the current documentation structure.

After verification, report the following:

- Documents changed and SSOTs designated
- What was deleted and why
- Validation performed
- Remaining candidates that need approval and unresolved risks

## Safety Boundaries

- Modify documents and code comments only. Do not change code behavior, configuration, types, or generated files.
- If repository instructions conflict with the user's request, stop and explain what conflicts.
- Do not invent uncertain facts or designate a canonical source without evidence. Check code, configuration, and ADRs first; if the answer is not there, ask the user.

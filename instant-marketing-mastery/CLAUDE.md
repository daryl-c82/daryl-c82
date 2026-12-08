# Instant Marketing Mastery — operating protocol

This folder is a Claude Code workspace for producing client marketing deliverables.
Run Claude Code from **this folder** so the commands in `.claude/commands/` are available.

## Every command follows this protocol

1. **Resolve the client.** The first word of the command arguments is the client slug
   (e.g. `jinspired`). Read `clients/<slug>/client-context.md`.
   - If the slug is missing or the folder does not exist, list the folders in `clients/`
     (excluding `_template`) and ask which client. Do not guess.
   - If `clients/<slug>/private/` exists, read it too. Never quote its contents in
     anything committed to git.
2. **Load the rules.** Read `.claude/copywriting-rules.md`. Client context overrides the
   global rules only where the client file says so explicitly.
3. **Check context completeness.** If a field the deliverable depends on is marked `TODO`
   or is empty, say which fields are missing and either ask, or proceed with clearly
   labelled assumptions — never invent facts about the client (prices, awards, partner
   names, statistics, testimonials).
4. **Ask for the brief.** Each command lists its required inputs. Ask for anything not
   supplied in the arguments, in a single grouped question.
5. **Produce the deliverable** in the command's output format.
6. **Run the compliance check** in `.claude/copywriting-rules.md` §7 and append the
   result as a short "Compliance & claims check" section.
7. **Save** the output to `outputs/<slug>/<command-name>/<YYYY-MM-DD>-<short-title>.md`
   (the `outputs/` folder is gitignored) and tell the user the path.

## Language

Default to UK English unless the client context specifies otherwise
(e.g. Bahasa Malaysia or Simplified Chinese variants for SEA audiences).

## What not to do

- Do not fabricate statistics, reviews, testimonials, case studies or credentials.
- Do not write medical, clinical or outcome claims for health and wellness clients
  beyond what the client context lists as approved claims.
- Do not commit anything from `outputs/` or `clients/*/private/`.

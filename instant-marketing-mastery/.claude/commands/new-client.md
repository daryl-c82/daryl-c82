---
description: Scaffold a new client folder from the template and pre-fill it from supplied material
argument-hint: <client-slug> [website URL or source files]
---

Arguments: $ARGUMENTS

1. Take the first word as the client slug. It must be lowercase letters, numbers and
   hyphens only. If it is missing or invalid, ask for one.
2. If `clients/<slug>/` already exists, stop and tell the user — never overwrite it.
3. Copy `clients/_template/client-context.md` to `clients/<slug>/client-context.md` and
   create an empty `clients/<slug>/private/` folder (gitignored) for confidential notes.
4. If a website URL or source files were supplied, read them and pre-fill the context file.
   - Only fill fields the sources actually support; leave the rest as `TODO`.
   - Put pricing, contract terms and performance data in `clients/<slug>/private/notes.md`,
     not in the context file.
5. Report: fields filled, fields still `TODO`, and the recommended next command
   (`/setup:onboarding-call <slug>`).

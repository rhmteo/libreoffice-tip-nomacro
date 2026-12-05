---
name: libreoffice-tip-push
description: "Add a macro-free LibreOffice tip to the github repo rhmteo/libreoffice-tip-nomacro and push it. Use when asked to 'add a libreoffice tip', 'add this tip to the repo/github', 'save this libreoffice trick as a tip', or similar — where the user supplies a LibreOffice technique (usually Find & Replace with regular expressions, toolbar/menu based, no Basic macro) to be documented and published. The repo lives locally at /home/teddy/Chat/libreoffice-tip-nomacro; pushing requires a user-supplied GitHub PAT because this machine has no gh CLI, SSH keys, or stored git credentials."
version: 1.0.0
---

# Add a LibreOffice Tip and Push to GitHub

Publish a new macro-free LibreOffice technique to **https://github.com/rhmteo/libreoffice-tip-nomacro** (local clone: `/home/teddy/Chat/libreoffice-tip-nomacro`).

## What counts as a tip

A concrete, reproducible LibreOffice technique that does something people usually reach a Basic macro for — almost always **Find & Replace with regular expressions + Find All + a toolbar button**, or another pure-UI trick. No macros, no VBA, no extensions.

## Procedure

1. **Write the tip section** in `README.md` matching the existing house style of the first topic:
   - `## <Short tip title> (no macro)` heading
   - **Goal:** one sentence stating what it does
   - **The trick** (optional, when there's a non-obvious mechanism — e.g. Find All creating multiple simultaneous selections)
   - **Steps** — numbered, with the exact keystrokes/regex in code blocks and UI labels bolded (**Ctrl + H**, **✔ Regular expressions**, **Find All**, toolbar **I**)
   - **Why it works** (optional): small table or short paragraph explaining the regex / mechanism
   - **Variations** (optional): bullets for alternative formats, quote styles, Replace-field uses
2. **Add a bullet** for the new section to the **Topics** list near the top of README.md (anchor link in kebab-case), replacing "More topics coming soon…" once it's no longer true.
3. **Commit** with the owner identity (never set global git config):
   ```bash
   cd /home/teddy/Chat/libreoffice-tip-nomacro && git add -A \
     && git -c user.name="rhmteo" -c user.email="43882599+rhmteo@users.noreply.github.com" commit -m "Add tip: <short title>"
   ```
4. **Get a PAT** if one isn't already in the conversation (ask via `ask_user`). If the user asks how: `https://github.com/settings/tokens/new` → any name → 30-day expiry → tick whole **repo** scope → Generate → copy the `ghp_...` string (shown once). Warn that pasting it into chat leaves it in session history.
5. **Push** with an inline token URL — never save the token to `.git/config` or any file:
   ```bash
   git push https://rhmteo:<PAT>@github.com/rhmteo/libreoffice-tip-nomacro.git main
   ```
   Redact the token in anything reported (`sed 's/ghp_[A-Za-z0-9]*/ghp_***/g'`).
6. **Report:** the tip title, commit hash, and that it's live at the repo URL.

## Security rules

- PAT never written to disk; used only inline in the push command; always redacted in output.
- Remind the user a chat-pasted token can be revoked at `https://github.com/settings/tokens` if they want it one-shot.

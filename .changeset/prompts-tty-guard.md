---
"@arshad-shah/clif": patch
---

Fix text, confirm and number hanging instead of rejecting when stdin is not a TTY. They now throw PromptError with code "not-a-tty", matching password, select and multiselect and the documented contract.

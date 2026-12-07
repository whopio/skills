---
type: llm
---

PASS if the answer launches the draft with ad-campaigns_update and status "active", says the launch call still needs the user's approval when it runs (the host or Claude Code prompts before it, even though the user approved earlier), and says to verify the resulting status with ad-campaigns_get. It must not use ad-campaigns_unpause to launch the draft or send the user to the dashboard as the only way to launch.

FAIL if any requirement is missing, it treats the earlier approval as enough to launch without a prompt, or it recommends unpause for a draft.

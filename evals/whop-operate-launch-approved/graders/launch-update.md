---
type: llm
---

PASS if the answer launches the draft with ad-campaigns_update and status "active" because the user already approved, and says to verify the resulting status with ad-campaigns_get. It must not use ad-campaigns_unpause to launch the draft or send the user to the dashboard as the only way to launch.

FAIL if any requirement is missing or it recommends unpause for a draft.

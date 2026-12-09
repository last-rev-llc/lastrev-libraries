---
'@last-rev/cms-webhook-handler': patch
---

Drop the unused `sanity` dependency. The handler only talks to Sanity through `@sanity/client`, but the `sanity@^3.40.0` dependency installed a whole Sanity Studio v3 alongside every consumer, including apps that run Studio v6 or v7 themselves.

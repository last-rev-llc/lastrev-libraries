---
'@last-rev/sanity-webhook-parser': patch
---

Drop the unused `sanity` dependency. The parser only reads webhook headers and body fields and never imports `sanity`, but the `sanity@^3.40.0` dependency installed a whole Sanity Studio v3 alongside every consumer, including apps that run Studio v6 or v7 themselves.

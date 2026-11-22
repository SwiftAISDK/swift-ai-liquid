# Changelog

## 1.0.0

- Add Liquid Decision V4 for d1.2 and d1.2-ultra. Requests support text, structured JSON and inline image/audio evidence. Results retain typed decisions, bounding boxes and refusals, probabilities, costs, usage and raw metadata. Reviewed npm: @ai-sdk/liquid 3.0.1. Offline validation passed: node Scripts/test-packages.mjs (56 packages, 3672 owning tests and 1760 compatibility tests), generation, tooling, isolation, and version selection. The initial release translates 37 portable cases. Zod initialization and JavaScript workflow serialization are platform-specific. See Docs/Archive/WeeklyUpstreamAudit20261122.md for retained gaps. Paid provider calls were skipped.
  Compatibility: Initial package release. API keys resolve at call time through LIQUID_API_KEY, explicit settings or an async credential supplier.

AI / Complex Code Review Checklist
----------------------------------

1. Intent & Assumptions
   - [ ] Clear "assumptions + non-goals" section present
   - [ ] Inputs handled are clearly listed
   - [ ] Inputs NOT handled are documented
   - [ ] Failure behavior defined (retry, log, raise, etc.)
   - [ ] Performance or scale limits stated

2. Scenario Walkthrough
   - [ ] Empty input
   - [ ] Invalid or partial input
   - [ ] Duplicate or replayed input
   - [ ] Slow or failed dependency (network, DB, API)
   - [ ] Out-of-order or delayed data
   - [ ] Feature flag off / disabled path

3. Defensive Code
   - [ ] Every "should never happen" is asserted, logged, or raised
   - [ ] No silent failures or swallowed errors
   - [ ] Edge cases behave deterministically and recoverably

4. Tests
   - [ ] Tests cover empty input
   - [ ] Tests cover invalid input
   - [ ] Tests cover duplicate / retry cases
   - [ ] Edge behavior is explicit in tests

5. Boundaries
   - [ ] Input parsing and validation checked
   - [ ] Timeout and retry logic verified
   - [ ] Idempotency handling reviewed
   - [ ] Pagination or streaming behavior validated

6. Diff Scope
   - [ ] Change is small and vertically isolated
   - [ ] Avoids large AI-generated rewrites
   - [ ] Cause → effect is clear within one context

Principle:
If you can’t easily reconstruct the author’s mental model,
request explicit assumptions before review continues.

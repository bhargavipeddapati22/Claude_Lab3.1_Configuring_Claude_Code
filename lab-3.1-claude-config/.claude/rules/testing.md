# Testing convention

- Every behaviour change ships with a test in `src/tests/`.
- Test names read as sentences: `test_free_shipping_threshold`, not `test_1`.
- Cover the boundary AND one case on each side of it.
- Run `pytest -q` before declaring a task done; all tests must pass.
- Do not weaken or delete a failing test to make the suite green — fix the code.
# Style rules

- Python 3.10+. Prefer clear, simple code over clever code.
- Type-hint public functions; add a one-line docstring saying what they return.
- Keep functions small and pure where possible (no hidden global state).
- Validate inputs early and raise `ValueError` with a clear message on bad input.
- Format with the project default (black-style, 88 cols) — don't hand-align.
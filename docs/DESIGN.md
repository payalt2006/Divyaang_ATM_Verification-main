# Design Notes - Divyaang ATM Verification

## Principles

- Voice-first interaction: every step is confirmed aloud for visually impaired users.
- Sequential verification reduces cognitive load - one factor at a time.
- Hardware feedback (servo) confirms a successful transaction in addition to audio prompts.

## Design decisions

- Keep the interface consistent with existing patterns in the codebase.
- Prioritise clarity over decoration; every element should help the user complete the primary task.
- Document significant visual changes here so future contributors understand the intent.

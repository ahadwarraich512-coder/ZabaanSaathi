# ZabaanSaathi

A Spanish-learning platform designed to guide learners from CEFR A1 through B2 with structured lessons, practice, assessments, progress tracking, and an AI tutor.

## Project status

This repository is being initialized. Before public launch, the application needs a complete curriculum, secure server-side lesson progression and device approvals, authenticated owner controls, and a configured AI provider for text and voice tutoring.

## Security

- Never commit Supabase service-role keys, AI provider secrets, or other private credentials.
- Browser applications may use only the Supabase publishable/anon key with correctly configured Row Level Security.
- Enforce lesson unlock rules and owner permissions on the server, not only in the browser.

## Planned modules

- Student registration and sign-in
- Device approval and owner dashboard
- CEFR A1, A2, B1, B2 learning paths
- Lesson practice, tests, corrections, and progress
- Multilingual AI tutor with text and voice practice

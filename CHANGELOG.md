# Changelog

All notable changes to this project are kept here.

## 1.0.0

First stable release.

- Feed it anything to learn and it quizzes you on a Leitner schedule so it sticks.
- Everyday assistant skills: ask, weather and notes.
- A learning layer that grows a local profile as you use it.
- Model write up via Google Gemini with a fallback chain, Claude optional, and a plain no-model fallback.
- Config loading hardened: a malformed config.toml is reported once and skipped instead of crashing.
- Test suite covering the core logic, the fallbacks and config resilience.

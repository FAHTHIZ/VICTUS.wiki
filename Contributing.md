# Contributing

Bug reports, ideas and pull requests are all welcome, including "this paragraph confused me". The
full guide is [CONTRIBUTING.md](https://github.com/FAHTHIZ/gamut/blob/main/CONTRIBUTING.md). The short version:

1. Fork the repository and keep each change to one topic. Please don't push extra branches to
   the main repository; `main` is the only long-lived branch.
2. Build with the `dev` preset and run `ctest --preset dev`. For doc changes,
   `python3 tools/lint/check_docs.py` checks links and ADR citations.
3. Write commit messages in the Conventional Commits style (`fix:`, `docs:`, `feat:`) with a body
   that says why.
4. Open a pull request. The template has a short checklist of what to run, and documentation-only
   changes can skip the GPU items.

## Other ways to help

- Run [the hardware validation script](https://github.com/FAHTHIZ/gamut/blob/main/docs/HARDWARE_VALIDATION.md) on a real GPU or phone. This
  is the single most useful thing anyone can do for the project right now.
- Try a template and tell us where you got stuck, in
  [Discussions](https://github.com/FAHTHIZ/gamut/discussions).
- Report security problems privately, as described in [SECURITY.md](https://github.com/FAHTHIZ/gamut/blob/main/SECURITY.md).

Everyone is expected to follow the [Code of Conduct](https://github.com/FAHTHIZ/gamut/blob/main/CODE_OF_CONDUCT.md).

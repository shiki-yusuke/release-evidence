# Changelog

## Unreleased

- The built CLI now requires Node.js `>=22.12.0` (previously `>=22`; 22.0–22.11 lack fixes that
  the toolchain needs, and Node.js 18/20 are end of life). Use Node.js 24 when updating build or deployment workflows.
- The development checkout requires Node.js `^22.13.0 || ^24.0.0 || >=26.0.0` for the test toolchain
  (Vitest does not support Node.js 23 or 25). CI tests on
  Node.js 22, 24, and 26.

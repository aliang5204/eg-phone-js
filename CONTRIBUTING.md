# Contributing

Thanks for helping improve eg-phone-js! Contributions in English or
Arabic are both welcome.

## Getting started

```bash
git clone https://github.com/mohmad-dev/eg-phone-js.git
cd eg-phone-js
npm install
npm test
```

Requirements: Node.js 20+ for development (the published package runs
on Node 18+ and in browsers). `npm test` builds the ESM + CommonJS
output with `tsc` and runs the built-in `node:test` suite — no extra
test dependencies.

## Guidelines

- **Zero runtime dependencies, always.** The whole point of this
  package is that it is tiny and dependency-free. TypeScript is the
  only dev dependency; please don't add more without discussing first.
- **Every change needs tests.** Add cases to `test/`; bug fixes should
  include a test that fails before the fix.
- **Real-world examples win.** If you hit an odd format in production
  (a new separator, a strange way users type `+20`, an Arabic-Indic
  digit variant), include the exact input in your issue or test.
- **Never overclaim operator detection.** Egypt has mobile number
  portability, so prefix → operator is "originally allocated to" only.
  Keep the portability warning attached to operator results.
- **Match the existing style:** strict TypeScript, small pure
  functions, options objects instead of positional flags, doc comments
  with examples, `null`/`false` for invalid user input instead of
  throwing.
- Run `npm test` and `npm run typecheck` before opening a pull
  request; CI runs the suite on Node 20, 22 and 24.

## Reporting bugs

Open an issue with:

1. The input you passed (exact string).
2. What you expected.
3. What you got.
4. Node.js / browser version.

Please don't post real personal phone numbers in issues — use a
clearly fake subscriber part such as `12345678`.

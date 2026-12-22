# Spin the Name

Spin the Name is a wheel spinner website. You enter a list of items, spin the wheel, and it picks one at random. The live site is at https://spinthename.net. The site supports 7 languages: English, Korean, Japanese, Traditional Chinese, Vietnamese, Thai, and Indonesian.

## Features

- **Wheel draw:** enter items and spin a canvas wheel to pick one.
- **Group pairing:** split a list into groups at random.
- **Calculators:** a basic calculator and a percent calculator.
- **Presentation order:** draw a speaking order, either all at once or one at a time.
- **Lunch menu:** pick a lunch option with the same wheel.
- **Share links:** the item list is stored in the URL hash, so a link restores the same list.

Random selection uses `crypto.getRandomValues`, the browser's cryptographic random number API.

## Tech stack

| Area | Technology |
|---|---|
| Framework | Astro 7.4.4 (static output) |
| Language | TypeScript 6.0.3, Astro components, `.mjs` tool scripts |
| Type and Astro checks | `@astrojs/check` 0.9.12 |
| Tests | Node.js built-in test runner (`node --test`) |
| Hosting | Cloudflare Workers Static Assets (`wrangler` 4.156.0) |

## Structure

- `src/lib/pages.ts`: the page list.
- `src/content/pages/<lang>/`: text for each informational page, one folder per language.
- `src/content/home/`: home page text.
- `src/lib/i18n.ts`: UI strings and the list of supported languages.
- `src/components/`: Astro components, including the wheel app.
- `src/client/`: browser-side scripts.
- `tools/`: build checks, screen tests, and performance tests.
- `test/unit/`: unit tests.

The site is built as static files (`output: 'static'`) into `dist/`.

## Running locally

Use Node.js 22.23.4 (see `.nvmrc`).

```sh
npm install
npm run dev      # development server
npm run build    # static build into dist/
npm run preview  # serve the built output locally
```

## Quality checks

- `npm test`: unit tests (23 test files).
- `npm run check`: TypeScript and Astro type checks.
- `npm run check:dist`: checks the built output.
- `npm run e2e`: screen tests that run in a browser against the build.
- `npm run perf`: performance test.
- `npm run verify`: runs all of the above in order.

The repository also includes a pre- and post-deploy check tool.

## License

This repository is licensed under the [PolyForm Strict License 1.0.0](https://polyformproject.org/licenses/strict/1.0.0).

- You may use it for non-commercial purposes such as personal study, research, and hobby projects.
- Commercial use is not permitted.
- Distributing the source code, or making modified versions and derivative works, is not permitted.

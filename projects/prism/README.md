# Prism

[Try the checkout](https://thamaraiselvans2005.github.io/prism/) · [Source and setup](https://github.com/ThamaraiselvanS2005/prism) · [Contribution guide](https://github.com/ThamaraiselvanS2005/prism/blob/main/CONTRIBUTING.md)

Prism helps learners test a multilingual interface. A button can still have the correct accessible name when someone using enlarged text can only see half of its label.

## Classroom exercise

1. Open the checkout, choose a second language and increase the text size to 200%.
2. Compare the single-line button with the wrapping version. Write down the words that disappear and which action a reader might misunderstand.
3. Try the [JSON comparison](https://thamaraiselvans2005.github.io/prism/#catalog-demo). Compare the incomplete example with the Tamil example. Explain how a valid translation file can lose a payment amount.
4. Propose a regression test that checks both the visible text and keyboard access.

## Local setup

Use Node.js 22 or later and run these commands in a terminal.

```sh
git clone https://github.com/ThamaraiselvanS2005/prism.git
cd prism
node scripts/check-translations.mjs examples/catalog/en.json examples/catalog/ta.json --strict
```

For a deliberately failing comparison, replace `ta.json` with `incomplete.json`. The examples contain fictional checkout text. No browser install is needed for the CLI comparison.

For the full local scanner, run the following in the same folder.

```sh
npm ci --ignore-scripts
npx playwright install chromium
node browser.mjs
node scripts/self-test.mjs
npm start
```

Open http://127.0.0.1:4177 and start with the bundled example. Use only sites you own or have permission to test.

## Contributing

[Open beginner tasks](https://github.com/ThamaraiselvanS2005/prism/issues?q=is%3Aopen+is%3Aissue+label%3A%22good+first+issue%22) include language examples and assistive technology checks. Check the thread before starting. Use synthetic data and include the steps needed to reproduce your result.

## Technology and license

JavaScript, Node.js, Playwright and axe-core. Prism's source code uses the [MIT license](https://github.com/ThamaraiselvanS2005/prism/blob/main/LICENSE).

A linter is a tool that analyzes code and helps you improve it. Linting is necessary to ensure your code is free of any issues and errors.

**How to lint?**
1. Write the code.
2. Compile it.
3. Analyze it with the linter.
4. Review the bugs identified by the tool.
5. Make changes to the code to resolve the bugs.
6. Link modules once the code is clean.
7. Analyze them with the linter.
8. Do manual code reviews.

---

## ESLint vs JSHint vs JSLint
| [ESLint](https://github.com/eslint/eslint) | [JSHint](https://github.com/jshint/jshint) | [JSLint](https://github.com/reid/node-jslint)
| :-: | :-: | :-: |
| 1st best JavaScript tool | 2nd best JavaScript tool | Long existing JavaScript tool |
| 24,713,701 weekly downloads | 482,195 weekly downloads | 35,550 weekly downloads |
| Lots of rules | Basic rules | Strict and not configurable |
| Understandable warnings/errors | Confusing warnings/errors |
| Customisable | Less customisable than ESLint | Can’t add custom rules |

---

## Which linter am I going to use?
I am going to use ESLint, mainly because it's the most popular one. I also like ESLint because of the easy to understand error, the errors are shown in a list in your terminal, with the exact line they are on. Beside the understandability of ESLint, I like that you can change the rules and choose how your code is going to look.

### My ESLint file
```javascript
module.exports = {
  env: {
    browser: true,
    es2021: true,
    node: true
  },
  extends: [
    'standard', // style guide
    "eslint:recommended", // using specific rules
    "plugin:eqeqeq-fix/recommended" // plugin that enables the 'eqeqeq' rule
  ],
  parserOptions: {
    ecmaVersion: 'latest',
    sourceType: 'module'
  },
  rules: { // customize the rules to your preferences
    semi: [2, "always"],
    quotes: [2, "double"],
    "camelcase": "off",
    "prefer-template": 2,
    "no-multiple-empty-lines": [2, { max: 3, maxBOF: 0 }],
    indent: 0
  }
}
```

---

### Sources:
- Bellairs, R. (2019, March 19). _What Is Lint Code? And Why Is Linting Important?_ Perforce Software. Retrieved March 13, 2022, from https://www.perforce.com/blog/qac/what-lint-code-and-why-linting-important
- Hartikainen, J. (2015, March 15). _A Comparison of JavaScript Linting Tools - SitePoint._ SitePoint. Retrieved March 13, 2022, from https://www.sitepoint.com/comparison-javascript-linting-tools/
- _List of available rules._ (n.d.). ESLint - Pluggable JavaScript Linter. https://eslint.org/docs/rules/
- _npm: eslint-plugin-eqeqeq-fix._ (2021, June 15). Npm. https://www.npmjs.com/package/eslint-plugin-eqeqeq-fix
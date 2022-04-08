## How did I construct the Javascript file?
1. Start with the variables
```javascript
const back_button = document.querySelector('.account section > button')
(names of the variables are in lower case and an underscore is used in between words)
```

2. Than the EventListener
```javascript
back_button.addEventListener("click", () => {
    history.back();
});
```

<details>
<summary>History API (used in the code above) explained:</summary>
`history.back()` or `history.go(-1)` causes the browser to move back one page in the session history. This is great to implement if you have a page that can be accessed from multiple places and you want the user to go back to the page they came from (and not a page you chose). If there is no previous page, `history.back()` does nothing.
</details>

---

## Coding standards
- Names of variables are all in lowercase
- In variable names, an underscore is used in between words
- `const` and `let` are used instead of `var`

---

### Sources:
- _History API - Web APIs | MDN._ (2021, September 14). MDN Web Docs. Retrieved March 12, 2022, from https://developer.mozilla.org/en-US/docs/Web/API/History_API
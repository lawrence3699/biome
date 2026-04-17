---
"@biomejs/biome": minor
---

Added the HTML lint rule [`useValidAutocomplete`](https://biomejs.dev/linter/rules/use-valid-autocomplete/), which enforce that ARIA properties are valid for the roles that are supported by the element.

```html
<a href="#" aria-checked></a>
```

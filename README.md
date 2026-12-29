# `biome lint --suppress` hangs on `noCommentText`

Reproduction for https://github.com/biomejs/biome/issues/13904.

```sh
npm install
npm run suppress
```

The command never ends, and `main.tsx` stays unchanged. `npm run lint` ends and reports the rule.

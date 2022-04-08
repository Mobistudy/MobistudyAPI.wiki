# Getting started


### Suggested VSCode settings and plugins

Linting and formatting, install:

- [ES-Lint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)
- [Editor config](https://marketplace.visualstudio.com/items?itemName=EditorConfig.EditorConfig)

Example configuration for VSCode:

```json
{
  "eslint.format.enable": true,
  "editor.formatOnSave": true,
  "editor.codeActionsOnSave": ["source.fixAll.eslint"],
  "eslint.validate": ["javascript"],
  "editor.bracketPairColorization.enabled": true,
  "editor.guides.bracketPairs":"active"
}
```

Other useful plugin:

- [Auto close tags](https://marketplace.visualstudio.com/items?itemName=formulahendry.auto-close-tag)
- [Auto rename tags](https://marketplace.visualstudio.com/items?itemName=formulahendry.auto-rename-tag)
- [Bracket Pair Colorizer](https://marketplace.visualstudio.com/items?itemName=CoenraadS.bracket-pair-colorizer)
- [Vetur](https://marketplace.visualstudio.com/items?itemName=octref.vetur)


# Styling

[General JS and CSS guidelines](https://blog.frankmtaylor.com/2021/10/21/a-small-guide-for-naming-stuff-in-front-end-code/).

- Prefer camelCase, but use hyphens if that makes sense.
- Names of functions should start with a verb (get, calculate, schedule, ...).
- Try to keep function short and compose them.
- Avoid creating functions for everything, especially if the code is only used in one place.

[General Vue guidelines](https://vuejs.org/v2/style-guide/).


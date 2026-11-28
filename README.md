## Sigma-10

[![Lint](https://github.com/SCP-JP/sigma/actions/workflows/lint.yaml/badge.svg)](https://github.com/SCP-JP/sigma/actions/workflows/lint.yaml)

This is the repository for the Japanese localization of the [Sigma-10 theme](https://scp-jp.wikidot.com/theme:site), the default CSS used to style the [JP SCP Wiki](https://scp-jp.wikidot.com/).

The theme was originally created by [Aelanna](https://www.wikidot.com/user:info/aelanna) under the name Sigma-9 and later developed into Sigma-10, which is presently maintained by the EN SCP Wiki Technical Team. The Japanese localization is based on the [EN Sigma-10 repository](https://github.com/scpwiki/sigma), tracked as a Git submodule, and is maintained by the JP SCP Wiki Technical Team.

This theme is available under the wiki's [Creative Commons Attribution-ShareAlike 3.0 license (CC-BY-SA)](https://creativecommons.org/licenses/by-sa/3.0/deed.ja).

Upon merging or pushing to the `main` branch, CSS will be deployed to [GitHub Pages](https://scp-jp.github.io/sigma/) so the artifacts can be used by the theme in production.

### Local development

Be sure you have `npm` installed, and then set up the development dependencies:

```
$ npm install
```

Once this is configured, there are a few scripts you can take advantage of:

```
$ npm run build         # Builds the theme and outputs to dist/
$ npm run clean         # Deletes dist/ and sigma.css
$ npm run stylelint     # Runs stylelint, reporting any code issues
$ npm run stylelint:fix # Runs stylelint, automatically fixing issues
$ npm run prettier      # Runs prettier, reporting any formatting issues
$ npm run prettier:fix  # Runs prettier, automatically fixing issues
$ npm run minify        # Minifies sigma.css and places it into dist/
```

# `jakxz/react-component-template`

## Motivation & Philosophy

I wanted a relatively minimalist [in JS land] starter for publishing a react package.

[tsdx](https://tsdx.io/) is great, but, their `example` folder did not work out of the box & did not quite scratch my itch because they hide too much of the config [specifically `tsconfig` and `eslintrc`] imho. I really like their typescript + storybook starter and I want to eventually include storybook support somehow.

This project is essentially a fork of what you get from [create-react-library](https://www.npmjs.com/package/create-react-library) without the reliance on an undocumented fork of microbundle (I genuinely cannot find the repo for microbundle-crl) and with updated dependencies.

I loved the simplicity of working with the svelte starter repos in some side projects, and I think keeping a template repository up to date is much easier than the generator approach, having worked on `generator-angular-fullstack` way back in the day.

## Stack:

- [microbundle](https://npm.im/microbundle) for rollup/packaging.
- [react-scripts](https://npm.im/react-scripts) for local testing and example app build & deploy.
- [husky v7+](https://npm.im/husky) for git hooks.
- [prettier](https://npm.im/prettier) & [pretty-quick](https://npm.im/pretty-quick) for formatting. Add your own prettierrc and modify  [eslint config](https://github.com/JaKXz/react-component-template/blob/master/.eslintrc.js) as you please.
- [typescript](http://npm.im/typescript)
- [react](https://npm.im/react)
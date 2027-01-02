## Vite
[vite/packages/create-vite at main · vitejs/vite](https://github.com/vitejs/vite/tree/main/packages/create-vite)を使ってプロジェクトファイルを作成
```shell
pnpm create vite
# or
pnpm create vite <project name> --template <template name>
```
`<template name>`は- `vanilla`, `vanilla-ts`,  `vue`, `vue-ts`, `react`, `react-ts`, `react-swc`, `react-swc-ts`, `preact`, `preact-ts`, `lit`, `lit-ts`, `svelte`, `svelte-ts`, `solid`, `solid-ts`,  `qwik`, `qwik-ts`が使える

プロジェクトツリー： `pnpm create vite anno --template vanilla`
```
.
├── index.html
├── package.json
├── public
│   └── vite.svg
└── src
    ├── counter.js
    ├── javascript.svg
    ├── main.js
    └── style.css
```

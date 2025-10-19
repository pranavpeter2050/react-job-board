# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Babel](https://babeljs.io/) (or [oxc](https://oxc.rs) when used in [rolldown-vite](https://vite.dev/guide/rolldown)) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.

## Crash Course Links / Utilities

- Install ES7+ React/Redux/React-Native snippets and use "**rafce**" (reactArrowFunctionExportComponent)

## Adding Tailwind CSS

Follow Tailwind CSS documentation to install using Vite, [here](https://tailwindcss.com/docs/installation/using-vite).

## Adding React Router

Earlier `npm i react-router-dom`, now `npmi react-router`. Official React router package. Read docs [here](https://reactrouter.com/start/data/installation)

- [NPM Pacakge Details page](https://www.npmjs.com/package/react-router-dom)
- [Github page](https://github.com/remix-run/react-router#readme)

## Adding and using `json-server`

Install `json-server` as a **Dev Depedency**.

```bash
npm i -D json-server
```

Define script in `package.json`

```json
"scripts": {
  // ... other scripts
  "server": "json-server --watch src/jobs.json --port 8000"
},
```

Now run `npm run server` and the json server should start at port 8000.

- [NPM Package Details page](https://www.npmjs.com/package/json-server)

## React Spinner NPM package

```bash
npm i react-spinners
```

- [NPM Package Details page](https://www.npmjs.com/package/react-spinners)
- [React Spinners by David Hu](https://www.davidhu.io/react-spinners/)

## Defining proxy in Vite

Proxy is used so that we don't have to define `http://localhost:8000` everywhere for our API backend (json-server). In a normal install using `create react`, we define proxy in the `package.json` file. In case of **Vite**, we need to define this in the **config** file.

In `vite.config.js` file under `server`, define `proxy` like:

```js
  server: {
    port: 3000,
    proxy: {
      '/api' : {
        target: 'http://localhost:8000',
        changeOrigin: true,
        rewrite: (path) => path.replace(/^\/api/, '')
      }
    }
  }
```

**TODO: Check "react-suspense". It allow to fetch data while rendering the UI. Currently, I am fetching the data after the UI is rendered.**

Some other things worth checking out for data-fetching in Reacct is: 

- React Query, Third party library
- SWR
- React 19, use-hook; Check out React 19n video by Traversy Media

These are apparently, relatively easier to use to achieve data-fetching in React.

## Building the Job Details page

We'll be using a **data-loader** from the `react-router` instead of making `useEffect` with API call.

## Handling Forms in React

There are multiple ways to handle this. The common way to do this would be to adding a state for every field in the form. 
React 19, has a new way called **actions** to handle form submission. In this project we use `onSubmit` event listner.

## React Toastify

- [NPM Package Details page](https://www.npmjs.com/package/react-toastify)

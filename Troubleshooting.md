You likely found this page because module resolution failed while using `vite-tsconfig-paths`. This page describes the possible issues you may have encountered with configuring the plugin. **This page is maintained by the community,** so feel free to contribute some advice that you feel is missing.

## You may need the `root` option

By default, the plugin uses the `root` option from your Vite config, which equals `process.cwd()` if not explicitly defined by you.

If you have `tsconfig.json` files **outside** that `root` folder, you need to give this plugin a different root so it can find those `tsconfig.json` files. This is done like so:
```ts
// If your Vite root is one folder deep in your monorepo, using
// this root will help the plugin find your tsconfig.json files
tsconfigPaths({
  root: '..'
})
```

## You may need the `projects` option

By default, the plugin tries to find a file called `tsconfig.json`, however if you're tsconfig is named something else (i.e. `tsconfig.base.json`) then you will need to specify the path to the tsconfig in the projects array.


```ts
tsconfigPaths({
  projects: [path.resolve(__dirname, 'tsconfig.base.json')],
})
```
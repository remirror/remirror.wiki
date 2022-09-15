This guide lays out the required steps to migrate from Remirror v1 to Remirror v2.

## Installing

If you are using TypeScript in your project, please remove all `@types/prosemirror-*` dependencies from your `package.json` file, for example, `@types/prosemirror-model` or `@types/prosemirror-view`.

After that, you can update all Remirror packages to the latest version. We recommend using the [`npm-check-updates`](https://www.npmjs.com/package/npm-check-updates) package to do this.

```bash
$ npx npm-check-updates --filter '/remirror|prosemirror/' --deep --upgrade --target greatest
```

The command above will update all Remirror packages to the latest version in your `package.json` file. Then you can install them with `npm install`, `yarn install`, or `pnpm install`.

## Deduplicate dependencies

Remirror is a monorepo with multiple packages, with which some package managers struggle nowadays. You could therefore end up with duplicate versions of the same package in your project. We recommend you to check your lockfile (usually `package-lock.json`, `yarn.lock` or `pnpm-lock.yaml`) if you have installed multiple versions of the same package. Look out especially for the following packages:

- `prosemirror-state`
- `prosemirror-model`
- `@remirror/core`
- `@remirror/pm`

If you find any duplicate versions, the easiest way is to remove the lockfile and the `node_modules` directory, then install your dependencies again. However, this will update **all** packages in your project, and you might not want to do that.

If you don't want to update all packages, you can only deduplicate the packages you need. Based on your package manager, you can choose different ways to do that. Here are the best practices for the most common package managers:

- `npm`: run [`npm dedupe`](https://docs.npmjs.com/cli/v8/commands/npm-dedupe)
- `yarn` v1: install and use a third-party tool [`yarn-deduplicate`](https://www.npmjs.com/package/yarn-deduplicate)
- `yarn` v2 or later: run [`yarn dedupe`](https://yarnpkg.com/en/docs/cli/dedupe) in your project root
- `pnpm`: install and use a third-party tool[`pnpm-deduplicate`](https://www.npmjs.com/package/pnpm-deduplicate)

After deduplicating, please verify in your lockfile again that there aren't any duplicated packages left.

## Updates TypeScript definitions

There are some differences between the typings in the `@types/prosemirror-*` packages and the official typings in the `prosemirror-*` package.

The most significant difference is that the official typings don't include `Schema` in the generic type.

```diff
- Transaction<Schema>
+ Transaction
```

And there are also some minor differences, for example, some parameters now have `readonly` added to them.

You can find more details about the typings differences here: [ProseMirror is now a TypeScript project](https://discuss.prosemirror.net/t/prosemirror-is-now-a-typescript-project/4624/).

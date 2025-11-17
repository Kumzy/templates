# Litestar Starter Templates

Quickly get started with a minimal Litestar starter template!

## Quick start

Head over to [litestar.dev](https://litestar.dev/templates) to get started quickly.

## Usage

You can use the `create-litestar` CLI to clone the latest template to an empty directory:

```sh-session
$ uvx create-litestar@latest [<dir>] [-t,--template=<template>]
```

**Example:** Clone `plugin` to `my-app` directory:

```sh-session
$ uvx create-litestar@latest my-app -t plugin
```

## Templates

Name | Description | Command   |
-----|-------------|-----------|
[Litestar](https://github.com/Kumzy/templates/templates/litestar) | Starter for an API | `uvx create-litestar@latest -t litestar` |
[Plugin](https://github.com/Kumzy/templates/templates/plugin) | Starter for a plugin | `uvx create-litestar@latest -t plugin` |
[Middleware](https://github.com/Kumzy/templates/templates/middleware) | Starter for a middleware| `uvx create-litestar@latest -t middleware` |

## Contribution

Each template is maintained in a folder (see [templates](https://github.com/Kumzy/templates/templates)).
For improvements, please open a Pull Request.

## License

[MIT](./LICENSE)

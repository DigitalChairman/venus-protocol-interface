# Venus Protocol Frontend

<p align="center">
  <img src="https://venus.io/share.png">
</p>

Official monorepo for the [Venus protocol](https://venus.io) frontend apps.

## Getting started

### Install dependencies with yarn

```ssh
yarn
```

### Start a development server for the dApp

```ssh
yarn start --filter=@venusprotocol/evm
```

### Start a development server for the landing page

```ssh
yarn start --filter=@venusprotocol/landing
```

## AI-assisted development

Use your preferred AI coding assistant in the repository root so it can understand the monorepo,
shared packages, and app-specific conventions. The assistant can help you navigate the dApp,
implement UI changes, update translations, and write or run focused tests; review its changes before
using them.

### Set up your development environment

1. Install the dependencies with `yarn`.
2. Configure the EVM app using `apps/evm/.env.template`. Use development RPC and subgraph endpoints;
   never put wallet private keys, recovery phrases, or production credentials in prompts, source
   files, or environment files shared with an AI service.
3. Start the dApp with `yarn start --filter=@venusprotocol/evm`.
4. Open the repository in your preferred editor and enable your coding assistant for the workspace.

### Work with an AI coding assistant

Give the assistant a focused task and relevant context, such as the affected page, expected behavior,
and existing tests. For example:

> Update the market table empty state to match the existing design system. Follow nearby component
> patterns, add a focused test, and run the relevant checks.

For this monorepo, useful tasks include:

- Tracing a user flow through `apps/evm/src` and its API hooks.
- Building UI with the shared components in `packages/ui`.
- Updating user-facing strings in the translation files under
  `apps/evm/src/libs/translations/translations`.
- Adding or updating tests alongside the affected feature.

Have the assistant explain changes that touch wallet connections, transaction signing, contract
interactions, generated files, or dependency configuration. Never let an AI agent sign or submit a
real transaction on your behalf; inspect all transaction details and verify changes yourself.

### Verify changes

Run the smallest checks that cover your changes, then expand as needed:

```sh
yarn workspace @venusprotocol/evm test
yarn workspace @venusprotocol/evm tsc
yarn workspace @venusprotocol/evm lint
```

Generated contract and subgraph files should be updated only with the documented generation scripts
in `apps/evm/README.md`, not edited by hand.

## Useful commands

Run tests

```ssh
yarn test
```

Check Typescript code

```ssh
yarn tsc
```

Lint code

```ssh
yarn lint
```

Format code

```
yarn format
```

Generate production builds

```ssh
yarn build
```

Copyright (c) 2023 Venus. This project is licensed under the MIT License; see [LICENSE](./LICENSE).

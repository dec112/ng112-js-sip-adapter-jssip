# AGENTS.md

## Project overview

`ng112-js-sip-adapter-jssip` is a TypeScript library that provides a SIP adapter for
[`ng112-js`](https://github.com/dec112/ng112-js) using [JsSIP](https://github.com/versatica/JsSIP)
as the underlying SIP stack. It enables ng112-js agents to send and receive SIP messages
(SMS-style) over WebSocket connections.

- **License:** AGPL-3.0-only (proprietary licenses available on request)
- **Author/Maintainer:** Gabriel Unterholzer (gabriel.unterholzer@dec112.at)
- **Version:** 0.7.1

## Repository layout

```
src/
  index.ts    – barrel file, re-exports JsSipAdapter
  jssip.ts    – main implementation: JsSipAdapter class implementing SipAdapter
dist/         – build output (gitignored, do not edit)
  main/       – CommonJS build
  module/     – ESNext build
```

There are no tests in this repository.

## Architecture

The single exported class is `JsSipAdapter` (`src/jssip.ts`), which implements the
`SipAdapter` interface from `ng112-js`. Key points:

- **Factory:** `JsSipAdapter.factory(config)` creates a new adapter instance. Pass this
  as `sipAdapterFactory` to `new Agent({ ... })` from `ng112-js`.
- **Socket selection:** At construction time it tries to `require('jssip-node-websocket')`
  (a peer dependency) for Node.js environments; if unavailable it falls back to JsSIP's
  built-in `WebSocketInterface` (browser).
- **Lifecycle:** `start()` connects and registers; `stop()` disconnects;
  `register()` is a no-op (JsSIP auto-registers); `unregister()` sends an unregister.
- **Messaging:** `message(target, body, options)` sends a SIP MESSAGE. The target URI is
  parsed via `jssip.URI.parse` before sending to avoid encoding issues.
- **Events:** The `delegate` object wires JsSIP UA events (`connected`, `registered`,
  `newMessage`, etc.) to the ng112-js delegate callbacks.
- **Unimplemented methods:** `subscribe()`, `unsubscribe()`, and `notify()` throw
  "Method not implemented."

## Build

```shell
npm install
npm run build
```

`npm run build` runs two TypeScript compilations:
- `build:main` → CommonJS output to `dist/main`
- `build:module` → ESNext output to `dist/module`

Both use the project's `tsconfig.json` (strict mode, `target: es2016`,
`module: commonjs`, `declaration: true`, `rootDir: ./src`, `outDir: ./dist`).

`prepublishOnly` runs the full build before publishing to npm.

## Dependencies

| Type | Package | Purpose |
|------|---------|---------|
| dependency | `jssip` | SIP stack |
| peerDependency | `ng112-js` | The library this adapter plugs into |
| peerDependency | `jssip-node-websocket` | WebSocket transport for Node.js |
| devDependency | `typescript`, `tslib`, `@types/node`, `ng112-js` | Build tooling |

## Conventions

- TypeScript strict mode is on (`strict`, `noImplicitAny`, `strictNullChecks`, etc.).
- Source lives only in `src/`; `dist/` is generated and gitignored.
- No test framework is configured.
- Commit messages are short and lowercase (e.g. "0.7.1", "Updated typescript build").

# Changelog

All notable changes to mcp-vitest are listed here, newest first. Versions follow [Semantic Versioning](https://semver.org).

## 0.6.1

- **Chore:** newer development tools. The API, the types and the supported versions do not change.

## 0.6.0

- **Changed (breaking):** needs vitest `^4.1.12 || ^5.0.3`. vitest 3 is no longer supported, because it has a security advisory without a fix.
- **Changed (breaking):** needs `@modelcontextprotocol/sdk` `^1.32.0`, or `@modelcontextprotocol/client` and `@modelcontextprotocol/server` `^2.3.0`. Older versions have security advisories.
- **Fixed:** the matcher types work with vitest 5. Result matchers return a promise under `.resolves` and `.rejects`.

## 0.5.1

- **Added:** `fakeAuthServer({ audience })` rejects a token that was made for another resource. The verifier now also checks `iss` and `nbf`.
- **Fixed:** `issuerPath` serves its metadata at the path that RFC 8414 asks for, so discovery by the SDK works.
- **Fixed:** `auth` on a stdio or in-process server throws. Before, it sent no credential and connected anyway.
- **Fixed:** an invalid `auth` header no longer puts the credential into the error message.
- **Fixed:** a second `close()` on a served handler no longer fails.
- **Fixed:** `toolManifest` and the other manifest helpers have real return types, not `Promise<unknown>`.

## 0.5.0

- **Added:** the `auth` option of `mcpTest` and `createMcpTest` sends a bearer token or your own headers.
- **Added:** `mcp-vitest/auth` with a fake OAuth server and helpers for auth challenges, metadata and tokens.
- **Changed (breaking):** `mcpTest()` no longer accepts a value of any type. Cast a server that has no type.

## 0.4.4

- **Docs:** the README shows measured benchmark numbers.

## 0.4.3

- **Docs:** a new top section in the README.

## 0.4.2

- **Docs:** the API reference moved to [mcp-vitest.nixrajput.com](https://mcp-vitest.nixrajput.com).

## 0.4.1

- **Docs:** the package description names external servers.

## 0.4.0

- **Added:** `mcpTest` tests a server that you cannot import. Give it a command to start or a URL.
- **Added:** `serveHandler` serves a fetch-style handler on a free local port.

## 0.3.0

- **Added:** `onSampling`, `onElicitation` and `onRoots` answer the requests of a server from the test.
- **Added:** `complete()` for prompt arguments and resource templates.
- **Added:** `createMcpTest` runs each test once for each protocol revision in `lifecycles`. `protocolVersion` holds a connection to one revision.
- **Changed:** servers on SDK v2 are tested with protocol revision 2026-07-28. Before, they ran on 2025-11-25.

## 0.2.1

- **Chore:** a report on size and speed for contributors. The package behaves as before.

## 0.2.0

- **Added:** `callTool` takes `onProgress`, `signal` and `timeoutMs`.
- **Added:** the matchers `toHaveContent` and `toMatchOutputSchema`.
- **Added:** `mcp-vitest/snapshot` with stable manifests of tools, resources, prompts and capabilities.
- **Added:** `mcp.notifications()` collects notifications and waits for one.
- **Changed:** the package has its first runtime dependency, `@cfworker/json-schema`.

## 0.1.1

- **Docs:** a new README.

## 0.1.0

- **Added:** `mcpTest` and `createMcpTest` run an MCP server in the test process, for both major versions of the MCP SDK.
- **Added:** typed matchers for tools, resources, prompts, text content and tool errors.

## 0.0.1

- A placeholder that reserved the package name.

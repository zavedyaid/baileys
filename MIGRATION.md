# Migrating to @zavedyaid/baileys v2

v2 is based on `@itsliaaa/baileys` 0.5.6 (Baileys v7) and the tree was restructured.

## install

```bash
npm i @zavedyaid/baileys@latest
# while v2 is still a release candidate:
npm i @zavedyaid/baileys@next
```

## import paths

The public API is unchanged: everything is still exported from the package root.

```js
import { makeWASocket, useMultiFileAuthState, delay, DisconnectReason } from '@zavedyaid/baileys'
```

## file mapping (if you import deep paths)

| before (itsliaaa 0.5.6) | after (zavedyaid 2.x) |
| --- | --- |
| `lib/index.js` | `src/index.js` |
| `lib/<Module>/...` | `src/<Module>/...` |
| `WAProto/index.js` | `proto/index.js` |

`<Module>` is one of `Addon`, `Defaults`, `Signal`, `Socket`, `Store`, `Transport`, `Types`, `Utils`, `WABinary`, `WAM`, `WAUSync`.

## coming from @zavedyaid/baileys 1.x

1.x was based on an older itsliaaa build with a `core/` layout. It is still published and
installable by exact version (`@zavedyaid/baileys@1.1.0`), but no longer maintained.

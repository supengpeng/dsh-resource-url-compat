# DSH 0.2.3-alpha.3 compatibility

The bundle targets DSH `0.2.3-alpha.3` and later `0.2.x` releases (`engines.dsh: ^0.2.3-alpha.2`). This page records the DSH surfaces the bundle uses and the review of the breaking changes listed under `docs/upgrade-guide/v0.2.3-alpha.2/` in the DSH checkout.

## Surfaces in use

| Surface | Use in this bundle | 0.2.3-alpha.3 change | Result |
|---|---|---|---|
| Client module loader | `window.__ModuleLoader__.load({ id, factory })`; the entry captures `require` with `setRequire` | Format unchanged | Loads as the row `resource-url-compat` |
| Module chunks | `require.async('./client.<family>.js')` for the five bodies | Chunk delivery unchanged | Media, image, font, archive, and binary chunks load on first use |
| React | `react` and `react/jsx-runtime` from the module table; no React copy is bundled | React 19 replaces React 18 | All five bodies render; the console shows no React errors |
| Slot standard props | Bodies read `content`, `resourceAddress`, `useTabInfo`, `scrollportRef`, and the bound `t`; extra props are ignored | `useTheme`, `useMediaQuery`, `useMobile`, and document hooks are added | No change; colors come from theme CSS variables |
| Slot DOM roots | Styles target the bundle's own `.dshrp-*` classes; no `[data-slot]` selectors | List, Factory, and hoc outlets gain item or root elements | No change; the bundle never selects outside its own subtree |
| Dynamic Client packages | `@deepseek-ai/dsh-client-ui-primitives/client` stays an optional build external; no chunk imports it today | `ui-slots`, `ui-primitives`, and `ui-dockkit` become `immediately` dynamic packages whose `/client` subpath is the recommended specifier | No change; the module table serves both the `/client` and root spellings |
| Bundle row package selection | The patch inserts `dsh-resource-url-compat`, the bundle's own package | A bundle row loads its bundle's package | The profile's installed copy loads |
| Document previews | `ctx.documentPreviews.register({ id, extensions, binaryExtensions, priority, title, loading: 'bytes-complete' })` | Registry contract unchanged | Five families register, and the viewer menu offers them |
| Document slot | `ctx.slots.inject('sidebar.right.tab.document', …)` with `key` and `locale` | Keyed slot contract unchanged | Bodies render in the file preview tab |
| Resource addresses | The Host and the bodies parse `dsh-resource://` authorities from the address string; `URL` getters are patched on older Chromium only | `protocolOf()` still reads `URL.hostname` | The repair remains necessary and produces the same addresses |
| Locale | `ctx.locale.register(ns, { zh, en })` and `ctx.locale.bind(ns)` | Contract unchanged | Dictionary labels render in both languages |

Skipped guides and why: `general-settings-group-slots`, `slot-class-name-props`, `session-panel-indicators`, `conversation-focus-kinds`, and the Forge, CUA, Desktop, SQLite, and tool-registry guides describe surfaces this bundle does not touch.

## Verification

```sh
node --test tests/*.test.mjs        # 57 pass
node scripts/build.mjs --verify     # entry and five chunks match their sources
```

In the DSH `0.2.3-alpha.3` Web client on 2026-11-30, opening `test-fixtures/sample.wav`, `sample.ttf`, `sample.zip`, and `sample.wasm` from **Workspace files** rendered the media, font, archive, and binary bodies; the bundle's detail page rendered its preview image; the URL probe reported the host already present, so no getter was installed; and the console carried no plugin error. An old WebView that still needs the URL repair remains unverified on this host, as recorded in `docs/TESTING.md`.

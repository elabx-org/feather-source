# elabx Feather source

Sideload elabx iOS apps with [Feather](https://github.com/khcrysalis/Feather):
add this source, then sign and install with your own certificate.

```
https://raw.githubusercontent.com/elabx-org/feather-source/main/source.json
```

| App | Releases from |
|---|---|
| Agent-OS | [elabx-org/agent-os-build](https://github.com/elabx-org/agent-os-build) and [agent-os](https://github.com/elabx-org/agent-os), tags `ios-build-*` |
| Test Engine | [elabx-org/test-engine-ios](https://github.com/elabx-org/test-engine-ios), tags `v*` |
| Grocassist | [elabx-org/grocassist-ios](https://github.com/elabx-org/grocassist-ios), tags `v*` |
| fusionha | [elabx-org/fusionha-ios](https://github.com/elabx-org/fusionha-ios), tags `build-*` |

This one source replaces the per-app sources (`test-engine-ios`, `grocassist-ios`,
`fusionha-ios`). Those repos still host each app's releases (the `.ipa` files must be
in a public repo so Feather can download them), but you only need to add this source.

`source.json` is rebuilt every 15 minutes (and on demand from the Actions tab)
from each app's newest releases (up to 5 versions each; a release's notes become
its "what's new"). To add an app, add an entry to `apps.json`: its public repo,
tag prefix, `.ipa` asset name and store details. Release names must end in
`<version> (build <n>)` or `<version> (<n>)`.

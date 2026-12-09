# yggcli

Most "guided setup" tools are a trap: they collect your answers, keep them in a hidden database,
and from then on you can only change your system through them. yggcli is a guided front door that
writes the plain config files the other repositories already read, then gets out of your way. You
can inspect what it wrote, edit it by hand, version it, and rerun yggcli without being locked in.

```bash
curl -fsSL https://raw.githubusercontent.com/yggdrasilhq/yggcli/main/install.sh | bash
yggcli                                   # the TUI: field by field, with the equivalent CLI flags beside it
yggcli --bootstrap --write-defaults      # or non-interactively
```

## What it writes

| File | Read by |
|---|---|
| `yggdrasil/ygg.local.toml` | [yggdrasil](https://github.com/yggdrasilhq/yggdrasil): host-build settings |
| `yggclient/yggclient.local.toml`, `yggclient/config/profiles.local.env` | [yggclient](https://github.com/yggdrasilhq/yggclient): endpoint profiles |
| `yggsync/ygg_sync.local.toml` | [yggsync](https://github.com/yggdrasilhq/yggsync): sync-engine defaults |

It can also bootstrap the workspace (clone the repos it needs), render the live
`~/.config/ygg_sync.toml`, fetch yggsync, apply the endpoint stack, and on Linux build and smoke-test
a server ISO. Android and Termux get the client-side stack only and are blocked from server builds
by design.

## Start using it

A first server, conservatively:

```bash
yggcli --bootstrap --write-defaults
yggcli --workspace ~/gh --build-iso --profile server
```

Keep `apt_proxy_mode=off`, `infisical_boot_mode=disabled` and `with_lts=false` until the first host
is alive; switch them on later only if you adopt those patterns. For an endpoint against an
existing server, exact fields go in with `--set`:

```bash
yggcli --workspace ~/gh \
  --set yggclient.profile_name=laptop \
  --set yggsync.notes_local=~/Documents/notes \
  --write-defaults --render-runtime-config
```

`yggcli --list-fields` and `yggcli --list-actions` print the whole override and action surface.

## Where to go next

- [docs/operator-manual.md](docs/operator-manual.md): every flow, TUI key, CLI flag, platform rule
  and troubleshooting step.
- [yggdocs](https://github.com/yggdrasilhq/yggdocs): the ecosystem's operations manual.

## License

GPL-3.0-or-later; documentation is CC BY-SA 4.0. Names and logos are covered by `TRADEMARKS.md`;
read `CONTRIBUTING.md` before sending a change.

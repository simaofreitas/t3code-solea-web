# T3 Code web client (Solea build)

A prebuilt web client from the Solea fork of [T3 Code](https://github.com/pingdotgg/t3code), with the Solea Guide, pipeline and review views. It replaces the web app your own `t3` server serves, so you keep your server, data and agents.

Built for **T3 Code 0.1.16**. The client and server must be the same version: check yours with `t3 --version`. Source maps are left out.

## Install

This works with the `t3` CLI, installed with `curl -fsSL https://t3.codes/install.sh | sh` or through npm. The desktop app packs its client inside `app.asar`, so it can't be swapped this way.

Run `t3 --version` once so the 0.1.16 runtime is downloaded, then:

```sh
git clone --depth 1 https://github.com/simaofreitas/t3code-solea-web /tmp/t3code-solea-web

RUNTIME="${T3CODE_HOME:-$HOME/.t3}/runtime/versions/0.1.16"
mv "$RUNTIME/client" "$RUNTIME/client.orig"
cp -R /tmp/t3code-solea-web/client "$RUNTIME/client"
```

Restart `t3` and reload the page.

## Undo

```sh
RUNTIME="${T3CODE_HOME:-$HOME/.t3}/runtime/versions/0.1.16"
rm -rf "$RUNTIME/client" && mv "$RUNTIME/client.orig" "$RUNTIME/client"
```

Updating `t3` to a new version also brings back the stock client, because each version has its own runtime folder.

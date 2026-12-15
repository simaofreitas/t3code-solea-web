# T3 Code web client (Solea build)

A prebuilt web client from the Solea fork of [T3 Code](https://github.com/pingdotgg/t3code), with the Solea Guide, pipeline and review views. Drop it into your own `t3` server and open it in the browser as usual.

Built from `t3` 0.1.15, commit `aac8797517`. Source maps are left out.

## Install

You need the npm build of the `t3` server. The desktop app packs its client inside `app.asar`, so it can't be swapped this way.

```sh
npm install -g t3@0.1.15
git clone --depth 1 https://github.com/simaofreitas/t3code-solea-web /tmp/t3code-solea-web

T3_DIST="$(npm root -g)/t3/dist"
mv "$T3_DIST/client" "$T3_DIST/client.orig"
cp -R /tmp/t3code-solea-web/client "$T3_DIST/client"
```

Restart `t3` and reload the page.

## Undo

```sh
T3_DIST="$(npm root -g)/t3/dist"
rm -rf "$T3_DIST/client" && mv "$T3_DIST/client.orig" "$T3_DIST/client"
```

Updating `t3` also puts the stock client back.

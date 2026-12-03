# Maqetin docs

Source of the Maqetin documentation, built with [Mintlify](https://mintlify.com).

## Preview locally

```
npm i -g mint
mint dev
```

The preview runs at `http://localhost:3000`. Run it at the root of the repo, where `docs.json` is.

## Check before you push

```
mint validate
mint broken-links
```

## Publishing

Mintlify deploys the `main` branch on every push.

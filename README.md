# DocPull registry

Signed web context packs for [DocPull](https://github.com/raintree-technology/docpull):
docs sites, pricing pages, terms of service, and changelogs that AI agents cite.
This is DocPull's default registry.

A recipe lists a pack's public sources, the page URLs it pins, and the content
hash of every page at build time. It holds no fetched content. When you install
a recipe, DocPull fetches each page on your machine, under your robots and rights
settings, and reports which pages still match the published hashes.

```bash
pip install 'docpull[provenance]'
export DOCPULL_REGISTRY_PUBLIC_KEY=k2wv0zPUlj88D66zXXQD86Knnt66MoJN2ztFitdDg00=
docpull init my-context
docpull add stripe@latest
```

With `DOCPULL_REGISTRY_PUBLIC_KEY` set, DocPull refuses an `index.json` that is
unsigned or does not match `index.json.sig`. Each recipe is also checked against
the sha256 in the index.

## Signing key

Ed25519 public key (base64):

```text
k2wv0zPUlj88D66zXXQD86Knnt66MoJN2ztFitdDg00=
```

## How packs are built

`.github/workflows/registry-rebuild.yml` in the DocPull repository syncs every
pack in [`registry/catalog.yaml`](https://github.com/raintree-technology/docpull/blob/main/registry/catalog.yaml)
once a day, respecting robots.txt. Pricing and terms packs fetch one page; crawled
sources stop at 300 pages. A pack gets a new version (`YYYY.M.D`) only when its pinned pages or their hashes changed.

To propose a pack, open a pull request against `registry/catalog.yaml` in the
DocPull repository. Do not edit this repository by hand: the next rebuild signs
and overwrites `index.json`.

# Kova for the web

Publishes the web version of the newest [Kova](https://github.com/KovaChat/Kova) release at [web.kova.alessiodam.dev](https://web.kova.alessiodam.dev). The code is in the main repository.

It has its own repository because it needs its own address: every page on the same address can read what Kova stores.

The workflow looks for a new release every hour and publishes it. To publish a release right away:

```sh
gh workflow run publish -R KovaChat/web
```

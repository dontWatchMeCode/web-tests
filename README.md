# Web Tests

TypeScript CLI for checking TLS certificates, finding broken links, and mirroring websites.

## Install

```bash
git clone https://github.com/dontWatchMeCode/web-tests.git
cd web-tests
npm ci
cp settings/examples/ssl.conf settings/ssl.conf
```

Node.js 16 or newer. Each command reads its own file from `settings/`, so copy the matching example for the ones you use. The files there and all generated output are ignored by Git.

## Commands

```bash
npm run ssl      # certificate validity for the hosts in settings/ssl.conf
npm run crawl    # recursive link check from settings/crawl.conf
npm run offline  # mirror the sites in settings/offline.conf
```

Check the [offline-mode limitations](docs/known-issues.md) before relying on a mirror.

The CLI sets `NODE_TLS_REJECT_UNAUTHORIZED=0` for every command, which disables Node.js certificate verification. Run it only where that is acceptable.

## Docs

- [Configuration, output directories and troubleshooting](docs/configuration.md)
- [Known issues and the security warning](docs/known-issues.md)

## License

Public domain under the [Unlicense](LICENSE).

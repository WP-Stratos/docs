# WP Stratos docs

The source for [docs.wpstratos.com](https://docs.wpstratos.com), built with [Mintlify](https://mintlify.com).

## Where things are

| Folder | What's in it |
| --- | --- |
| `plugins/` | Aero, WP Postman, WP Stratos AI and WP Stratos Environment |
| `cloud-panel/`, `domains/` | The Cloud Panel, domains and DNS |
| `troubleshooting/` | Common problems, FAQ and background |
| `snippets/` | The version notes shown at the top of plugin pages |
| `images/` | Screenshots and logos |
| `docs.json` | Navigation, redirects and theme |

## Preview your changes

```bash
npm i -g mint
```

```bash
mint dev
```

Before you open a pull request, check for broken links:

```bash
mint broken-links
```

Anything merged into `main` goes live.

## When a plugin gets a new release

1. Update the version in its file under `snippets/`
2. Add a version badge to new settings, like `<Badge color="blue">2.12+</Badge>`
3. If you rename a page, add a redirect to `docs.json`

Writing rules are in [AGENTS.md](AGENTS.md).

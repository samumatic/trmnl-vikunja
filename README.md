# <img src="docs/icon.svg" alt="Vikunja Tasks icon" width="40" align="right"> Vikunja Tasks

The open tasks of your [Vikunja](https://vikunja.io) as a calm checklist on [TRMNL](https://trmnl.com) e-paper displays, the most pressing first.

**[Install on TRMNL](https://trmnl.com/recipes/vikunja-tasks-537779)**

![Full layout](docs/full.png)

| Portrait | TRMNL X | Half (vertical) |
|---|---|---|
| ![Portrait](docs/portrait.png) | ![TRMNL X](docs/trmnl-x.png) | ![Half vertical](docs/half_vertical.png) |

| Half (horizontal) | Quadrant |
|---|---|
| ![Half horizontal](docs/half_horizontal.png) | ![Quadrant](docs/quadrant.png) |

## Features

- One project, several or all; with several, tasks are grouped by project
- Due dates in plain words (*Today 18:00*, *Tomorrow*, *2 days late*), late tasks filled black
- Priority marks, people and labels
- Tasks ticked off today stay on the list, struck through, until midnight
- Optional: only what is due by tomorrow, or any [Vikunja filter](https://vikunja.io/docs/filters)
- German or English
- All four TRMNL layouts, in portrait and on TRMNL X

Read only: the plugin never changes anything in Vikunja.

## Setup

1. In Vikunja, open **Settings → API Tokens** and create a token with **Projects: Read All** and **Tasks: Read All**.
2. Add the plugin to TRMNL and paste the token. For your own server, also enter its address (e.g. `https://tasks.example.com`); it must be reachable from the internet.
3. Optional: choose projects by name or ID.

Without a token the plugin shows sample tasks.

## Development

Uses [trmnlp](https://github.com/usetrmnl/trmnlp) through Docker:

```sh
bin/trmnlp serve   # live preview at http://localhost:4567
bin/trmnlp lint
bin/trmnlp test
```

Set `VIKUNJA_URL` and `VIKUNJA_TOKEN` to preview your own tasks.

## License

MIT, see [LICENSE](LICENSE). Not affiliated with Vikunja.

# Human Readiness (readiness.org)

Hugo site for Human Readiness — AI readiness intelligence for enterprise leaders. Built on PaperMod theme, deployed via Netlify.

## Architecture

**Hugo static site** with custom layouts, data-driven pages, and Netlify deployment.

### Content Sections

| Section | URL | Layout | Description |
|---------|-----|--------|-------------|
| Home | `/` | `layouts/index.html` | Landing page with signal feed |
| Scan | `/intel/` | `layouts/intel/list.html` | Curated intel feed (from `data/intel.json`) |
| Profile | `/diagnostic/` | `layouts/diagnostic/list.html` | AI readiness diagnostic tool |
| Research | `/research/` | `layouts/research/list.html` | Research section |
| Warning List | `/research/warning-list/` | `layouts/research/warning-list.html` | Grove-powered warning list (from `data/grove-index.json`) |
| Notes | `/essays/` | `layouts/essays/list.html` | Published essays |
| About | `/about/` | `layouts/about/list.html` | Andus Labs info |
| Trilogy essays | `/renaissance/`, `/human-element/`, `/manifesto/` | Custom list layouts | Long-form essays |

### Data Files (`data/`)

| File | Purpose |
|------|---------|
| `intel.json` | Curated intel articles by pillar (published from Reader) |
| `signal.json` | Signal feed data for homepage |
| `grove-index.json` | Grove OS Index entries for warning list page |

### Key Files

```
hugo.toml              # Site config, menu, params
netlify.toml           # Build settings (Hugo 0.146.0)
layouts/
  index.html           # Homepage
  partials/
    extend_head.html   # Custom CSS (typography, design system)
    header.html        # Custom nav
    footer.html        # Custom footer
  _default/
    baseof.html        # Base template
    single.html        # Single page template
assets/css/extended/
  custom.css           # Additional CSS overrides
static/
  images/              # All site images
  api/trilogy.json     # Trilogy data endpoint
  llms.txt             # LLM-readable site description
content/
  _index.md            # Homepage content
  (section)/_index.md  # Each section's content
```

### Design System

- **Typography:** IBM Plex Mono (labels/nav) + Georgia (body/titles)
- **Colors:** #1A064B (deep purple text), #6B6B6B (muted), #C5C5C5 (link underlines)
- **Theme:** PaperMod (git submodule), heavily customized via layouts and CSS

## Setup

### Prerequisites

- [Hugo](https://gohugo.io/installation/) v0.146.0+ (extended edition)
- Git (for PaperMod theme submodule)

### Local Development

```bash
# Clone with submodules (PaperMod theme)
git clone --recurse-submodules https://github.com/cperry248-hash/hosai.git
cd hosai

# If you already cloned without submodules:
git submodule update --init --recursive

# Run local dev server
hugo server -D

# Site runs at http://localhost:1313
```

### Branches

- `main` — Production
- `staging` — Staging/development (currently active branch)

### Deployment

Netlify auto-deploys on push. Build command: `hugo --gc --minify`

To deploy manually:
```bash
# Install Netlify CLI
npm install -g netlify-cli

# Deploy
netlify deploy --prod
```

### Updating Intel Data

Intel articles are published from the [Reader](https://github.com/cperry248-hash/chris-perry-reader) app via its `publish-intel.js` function, which commits `data/intel.json` to this repo via the GitHub API.

## Integration with Reader

The Reader and this site work together:
- **Reader** curates and publishes intel articles → writes `data/intel.json` to this repo
- **Reader** publishes Grove entries → `data/grove-index.json`
- **This site** renders that data on Scan, Research, and Warning List pages

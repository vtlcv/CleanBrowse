# CleanBrowse

Private · Smart · Clean Browsing

A responsive personal web dashboard for launching websites and managing bookmarks, local launch history, and privacy information.

## Version 0.1.0
- Responsive dark-tech interface for iPad, iPhone, and desktop
- Launch a website or search query in a new Safari tab
- Google, Bing, and DuckDuckGo search options
- Local bookmarks: add, search, open, and remove
- Local launch history: search and clear
- Privacy center with transparent capability notes
- Local browser storage; no account or backend required

## Important limitation
CleanBrowse is a website launcher, not a replacement browser. Websites open in Safari. A normal webpage cannot inspect or block ads, trackers, pop-ups, or network requests inside Safari. Safari ad blocking would require a separate Safari Content Blocker extension and native companion app, or another browser-level solution.

## Technology
HTML, CSS, vanilla JavaScript, GitHub Pages. Supabase integration is planned for a later phase.

## Data
Bookmarks, history, and search preference are stored in this browser's localStorage. They are not synced between devices. Do not store sensitive information here.

## Deployment
GitHub Pages is configured to deploy from the GitHub Actions workflow in .github/workflows/pages.yml. In repository Settings → Pages, set the build and deployment source to GitHub Actions.

## Roadmap
1. Frontend dashboard
2. Local browser-launch and management features
3. Dedicated Supabase project and secure data access
4. Optional native Safari content blocker companion app

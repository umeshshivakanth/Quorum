# 10. Frontend architecture
- **State:** the server state lives in TanStack Query (REST). The live state is a Zustand store with one slice per underlying, updated only by the SignalR client. Components subscribe with selectors, so a tick re-renders only the widgets that changed.
- **Routing:** `/` cockpit, `/chart/:underlying`, `/options/:underlying`, `/premarket`, `/ai`, `/journal`, `/history`, `/backtest`, `/ledger/*`, `/settings`, `/health`, `/logs`, `/help/*`. Auth guard on the root.
- **Cockpit layout:** a CSS grid with draggable/resizable widgets (`react-grid-layout`); the layout is persisted via `/chart-prefs`-style user settings. A decision strip is pinned on top.
- **Charts:** a wrapper component around Lightweight Charts v5 with typed overlay plugins (VWAP bands, levels, markers, volume profile as a custom series or side pane). Overlays are data-driven from snapshot fields; there is no indicator math in the browser.
- **Order UX:** the ticket opens a confirmation dialog showing guards evaluated by the server (dry-run endpoint `POST /orders?dryRun=true`), then sends. Keyboard shortcuts need a second confirm.
- **Staleness:** every live value carries `asOf`; a shared `<Fresh>` wrapper dims it and shows its age when it is past its cadence (NFR-UX-3).
- **Accessibility:** bull and bear use colour **plus** a glyph (▲/▼); WCAG AA contrast in the dark theme.
- **Mobile:** read-only routes (`/m`) for the decision strip, signals, positions and alerts.

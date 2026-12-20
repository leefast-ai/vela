---
name: vela
description: Build React 19 + Tailwind CSS v4 interfaces with Vela MIT components. Use when installing from https://vela.leefast.com/r, wiring AI approval flows, or auditing a Vela UI change.
---

# Vela

Install this skill with `npx skills add leefast-ai/vela`.

Use the six-step loop below for every Vela UI task. Stay on the MIT registry unless the user already has a Pro license.

## 1. Sniff

Read the host project before writing UI.

- Check `package.json` for React 19, Tailwind CSS v4, and any `@vela/*` packages.
- Check `components.json` and the global CSS entry.
- If `@vela/ui` is already installed, stay on the package track. Do not copy `/r/` or `/r/s/` files into that project.
- If the host has no `@vela/*` packages, use the public Schema v2 registry:
  - Catalog: `https://vela.leefast.com/r/registry.json`
  - Item: `https://vela.leefast.com/r/<name>.json`
- Record the current look, accent, and light/dark mode. Do not invent a second token system.

## 2. Sketch

Write the page regions, states, and empty/error cases before picking components.

- Name the primary action, the data the user must confirm, and the keyboard path.
- Prefer one approval surface over a pile of disconnected cards.
- Keep native `<select>`, `<input type="date">`, `<input type="time">`, and `<input type="color">` out of the sketch.

## 3. Find

Choose the smallest MIT item that matches the sketch.

- Search the public catalog by short slug: `button`, `dialog`, `approval-request`.
- `vela-*` aliases resolve to the same MIT item.
- If the catalog marks an item Pro, stop and point the user at `/pricing`. Do not fetch `/r/<pro>.json` expecting source.
- Pro source lives only at `/r/pro/<name>.json` with `Authorization: Bearer ${VELA_LICENSE_KEY}` or `X-Vela-License-Key`.

## 4. Install

Install MIT items with the public registry. No account and no license key.

```bash
npx shadcn@latest add https://vela.leefast.com/r/approval-request
npx shadcn@latest add https://vela.leefast.com/r/theme
```

After `components.json` registries are set:

```json
{
  "registries": {
    "@vela": "https://vela.leefast.com/r/{name}.json"
  }
}
```

```bash
npx shadcn@latest add @vela/button @vela/approval-request
```

Install only the listed npm `dependencies`. Do not add ApexCharts for MIT work.

## 5. Wire

Drop the installed files in unmodified first, then connect real data.

- Keep the generated `@vela-source` fingerprint header.
- Pass copy through `labels` props. Do not hardcode a second locale runtime unless the host already uses one.
- Honor `prefers-reduced-motion`. Keep focus rings visible.
- Switch look and accent with `data-vela-look` and `data-vela-accent` on a parent element. Do not reload the page.

## 6. Audit

Check the result before handing it back.

- `npx tsc --noEmit` reports 0 errors.
- The installed tree contains 0 `@vela/` imports on the standalone track.
- No native select, date, time, or color inputs.
- MIT pages never include Pro source.
- Light and dark mode both keep readable contrast.
- The approval demo can be completed with keyboard only.

If any check fails, fix the host wiring. Do not patch Vela source in place unless the user asked for a local fork.

---
title: 'Panel options'
description: 'Configure the view, slow-query threshold, summary cards, filters, and CSV export.'
sidebar_position: 3
---

Edit the panel to change its saved defaults.

| Option                         | Type   | Default | Purpose                                                                     |
| ------------------------------ | ------ | ------- | --------------------------------------------------------------------------- |
| Default view                   | Select | Both    | Displays the table, bars, or both.                                          |
| Slow query threshold (seconds) | Number | `30`    | Highlights elapsed durations at or above this threshold. Zero is permitted. |
| Show summary                   | Toggle | On      | Displays aggregate timing and count cards.                                  |

## Use the toolbar

Choose **Table**, **Bars**, or **Table + bars** for the current view. Filter by panel title, source identifier, or state. Sort by elapsed time or title. **Group by source** combines durations into source-group bars; mixed-source panels remain a single group.

**Export CSV** downloads the filtered table. It includes panel titles, source identifiers, states, and numeric metadata. Review these details before sharing.

**Clear observations** discards the current measurements and history and ignores earlier requests. It does not refresh dashboard data. Use Grafana's **Refresh** control for a new measurement window.

The history holds up to 50 terminal durations per panel. Navigation, unmounting, or reloading discards it. Refer to [Timing definitions](data-formats.md) before comparing totals.

---
title: 'Examples'
description: 'Investigate slow dashboard queries without issuing extra queries from Panel Metrics.'
sidebar_position: 4
---

## Find a slow panel

1. Add **Panel Metrics** to a Scenes dashboard on Grafana 13.1.8 or later.
2. Keep it visible alongside the panels you want to observe.
3. Set **Slow query threshold (seconds)** to `30` and **Default view** to **Both**.
4. Use Grafana's **Refresh** control. Expand or scroll to lazy panels yourself; Panel Metrics does not activate them.
5. Sort by duration to find long-running queries. Compare **Loading**, **Streaming**, and terminal states.
6. Inspect the slow panel's own query and data source diagnostics before changing it.

A cumulative total above dashboard wall time can be expected: overlapping panel requests are added together. It is not server CPU time.

## Compare source groups

Select **Group by source**, filter the table to the relevant panels, and compare the bars. Source groups use data source identifiers, not measured server utilization. Download the filtered CSV when you need a record; sanitize panel titles and identifiers before sharing.

## Start a fresh observation window

Select **Clear observations**, then **Refresh**. Keep the metrics panel visible throughout the request. Refer to [Troubleshooting](troubleshooting.md) when a panel remains unobserved.

## Illustrated example

![Panel Metrics showing synthetic slow, fast, queued, and failed query results.](img/dashboard-execution.png)

Panel Metrics showing synthetic slow, fast, queued, and failed query results.

---
title: 'Troubleshooting'
description: 'Resolve unavailable contexts and understand missing or unexpected durations.'
sidebar_position: 5
---

- These are query lifecycle measurements, **not final grid/chart rendering times**. Per-source server CPU time, independent queue duration, and Splunk search-job progress are not generically available.
- A data source that completes a job-submission request and later issues separate polling requests cannot be reconstructed as one job. Splunk-specific integration has not been verified.
- Streaming queries can remain active indefinitely. Cancellation is not consistently exposed; observable provider deactivation is marked Interrupted.
- Not observed can mean lazy loading, no query, cleared observations, or unsupported provider metadata. It does not mean zero milliseconds.
- Keep the metrics panel visible: Grafana can unmount offscreen panels. Navigation, unmounting and reload discard history. SDK timestamps may recover existing request durations, but missed first-data events cannot be recovered.
- Collection is local to this browser session, with limits of 1,000 panels, 10,000 scene nodes, and 50 terminal durations per panel. It does not measure other users, alerting, or server-side rendering.
- For an unavailable message, check the Grafana version and dashboard context. Report the version, screenshot and a sanitized reproducer through the issue tracker.

If these checks do not resolve the problem, [report an issue](https://github.com/digitalrcs/grafana-panel-metrics/issues) with Grafana and plugin versions, browser details, and a sanitized reproducer. Omit credentials, customer records, and sensitive dashboard content.

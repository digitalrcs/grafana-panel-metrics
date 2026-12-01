---
title: 'Data formats and timing definitions'
description: 'Interpret observed durations, statuses, statistics, and session history.'
sidebar_position: 2
---

This visualization has no input data-frame schema and runs no queries. It observes other panels in the same Scenes dashboard through a read-only internal adapter. It does not collect data from other users or server-side alerting.

## Interpret the measurements

| Measurement              | Definition                                                                                                                      |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------- |
| Elapsed / SDK timestamps | Request end minus request start; a live timer while Loading or Streaming.                                                       |
| Observed estimate        | Completion was observed without a valid SDK end timestamp. Observation delay can be included.                                   |
| First data               | Time to a nonempty response after the collector saw Loading. Unavailable if collection began too late.                          |
| Processing               | Grafana's dataProcessingTime when supplied. This is not visualization paint time.                                               |
| Rows / frames            | Latest panel data counts, after transformations when provided by a transformer.                                                 |
| Queries                  | Non-hidden query targets, not HTTP requests.                                                                                    |
| Longest                  | Largest current panel duration, including live elapsed time.                                                                    |
| Cumulative               | Sum of current panel durations. Overlapping requests are added; this is not dashboard wall time or server CPU usage.            |
| Latest request span      | Earliest latest-request start to latest end, or now for active requests. Can combine different refresh cycles and include gaps. |
| Average / P95            | Mean / nearest-rank 95th percentile across measured filtered panels, including active requests and errors.                      |
| Last 50 runs             | Terminal durations in completion order, including errors; the x-axis is not wall-clock time.                                    |

Summaries follow the current filter. Unknown values show a dash. Shared-query consumers can count the same underlying query more than once in cumulative totals. **Clear observations** discards current observations/history and ignores earlier requests; it does not refresh data. Use Grafana Refresh afterward for a new measurement window.

## Source grouping and states

Source labels are Grafana data source UIDs. A mixed-source panel remains one combined group; its elapsed time is not attributed separately to every source. States include **Loading**, **Streaming**, **Done**, **Error**, **Interrupted**, and **Not observed**. Loading and streaming timers continue until Grafana reports a terminal state.

An elapsed time of 324 seconds displays as **5.40 m**. **Not observed** is unknown, not zero. Refer to [Troubleshooting](troubleshooting.md) for collection boundaries.

---
name: data-product-design
description: Design dashboards and analytical screens around a user's decision. Use when choosing maps, tables, charts, metrics, filters or drill-downs for a data product.
---

# Data product design

Identify who will use the screen, the question they need to answer, and what action follows. If several questions compete, choose the one that determines the main view. Use the user's language for the design and interface labels.

## Establish what the data supports

Inspect the relevant schema, sample or metric definition. Identify what one row represents, its units, time window, aggregation and any denominator. Check how filters affect the population. Distinguish zero, missing, suppressed and unavailable values. Keep model estimates and simulated outcomes identifiable. Label illustrative data if the source lacks observations.

## Choose a primary view

| User question | Useful starting point |
| --- | --- |
| Where does a pattern occur? | Map with a visible legend and a linked location lookup. Check whether a count or rate answers the question before coloring areas. |
| Which option ranks highest? | Sorted bars for comparison, or a sorted table when exact values and several attributes drive the choice. |
| What changed over time? | Line chart with explicit time intervals and visible gaps for missing observations. |
| Is the result within target? | A value with its unit, period, target and direction of improvement. |
| Which record needs attention? | A filterable table with meaningful row labels and an action anchored to the selected record. |

Add a secondary view only when it answers the next question. For example, a transit planner comparing evening departures might first rank scenarios by additional residents reached, then select a row to see the affected areas on a map. Show the baseline service and selected hour alongside the result.

## Specify the interaction

Give the main view the space needed for its labels and data. Anchor global filters where their scope is visible. Place local controls, units and legends beside the values they change or explain. Define the default selection, reset behavior and what happens to an active selection after filtering. Keep comparisons on consistent scales and disclose any changing denominator. Use labels or shapes alongside color for critical distinctions.

On a narrow screen, preserve the decision sequence and keep the active filter summary visible. Provide a usable route to exact values when hover is unavailable. Distinguish a valid empty result from a loading or data error.

Deliver a concise screen specification with the primary question, chosen views, metric definitions, filter behavior and narrow layout. Close with a check using a representative record or scenario: trace the selection through each view and confirm the units, scope and resulting action agree. Identify untested behavior when only a design brief is available.

---
title: "Launching the Konneal news section"
description: "Konneal now publishes product updates, release notes, and technical notes on knowledge annealment for standards."
author: "Konneal"
date: 2026-12-11
subjects:
  - Konneal
  - Knowledge Annealment
---

Konneal is knowledge annealment for standards — measurable, citable, executable. It runs structured passes over a standards organization's authored corpus to serve a question-answering service in which every answer cites the exact publication, edition, and clause, and conformance rules execute against machine-readable models.

The product is organized into three packages under the `@konneal` scope. The engine (`@konneal/engine`) handles hybrid retrieval, citation-grounded answers, and conformance by execution. The client (`@konneal/client`) defines the publisher-site contract for rendering answers, citations, and verification results. The scaffolding tool (`@konneal/create-publisher`) scaffolds a publisher deployment from an organization's existing assets.

This news section records product releases, technical notes on the annealment method, and updates across the engine, client, and publisher tooling. Each post is also emitted as a NewsML-G2 feed item alongside the static site build.

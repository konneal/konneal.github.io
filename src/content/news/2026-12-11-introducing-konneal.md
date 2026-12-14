---
title: "Introducing Konneal: knowledge annealment for standards"
description: "Konneal serves a standards organization's publications as a question-answering service — answers cited to the exact publication, edition, and clause, and conformance decided by executing machine-readable rules."
author: "Konneal"
date: 2026-12-11
subjects:
  - Konneal
  - Knowledge Annealment
---

Konneal serves a standards organization's publications as a
question-answering service: members and committees ask questions in
everyday words, and the answers arrive cited to the exact publication,
edition, and clause, with conformance questions decided by executing
machine-readable rules against the corpus. The method behind the
service is knowledge annealment — measurable, citable, executable —
and it is the reason the answers can carry citations and verdicts
rather than summaries. Konneal is developed and delivered by Ribose
Inc., and every part of it ships as open-source packages.

The service exists because a standards organization's corpus is its
most consulted asset and its least queryable one. The publications
answer in defined terms while members ask in everyday words; a clause
that settles a question sits inside a document that a search box can
find but not cite; and the questions that require precision arrive at
the secretariat, where they queue for expert time. A plain-text index
over such a corpus finds topics. It cannot tell the reader which
edition governs, which clause carries the requirement, or whether a
proposed design conforms — and in standards work, an answer that
cannot be cited is not an answer.

The costs of the gap fall on every party the organization serves. A
member who cannot find the governing clause asks the secretariat, and
the secretariat answers the same questions repeatedly from expert
time that the committee needs for drafting. A laboratory assessing a
design against a requirement reads the whole document to locate the
one clause that applies, and cannot show an assessor which clause it
relied on beyond a page reference. A committee revising an edition
cannot easily ask its own corpus which clauses a change touches. The
corpus contains every answer; the organization's members cannot
address their questions to it.

## Knowledge annealment

Annealment is the degree to which knowledge is bound into structure a
machine can traverse and compute, and it is a property of the corpus
rather than of the model. The name borrows from metallurgy: annealing
is the heat treatment that turns soft metal into a durable structure,
and annealment is the treatment that turns prose — which a human must
read and interpret — into structure a machine can run. Repeated
passes add verified structure to a corpus until the corpus becomes
measurable, citable, and executable.

The method organizes that structure as a ladder of ten rungs, each
named for the capability it binds into the corpus: Locate, which
establishes where every statement lives; Extract, which lifts clauses
into addressable units; Nomenclature, which binds terms to their
definitions; Geometry, Composition, and the units and quantities they
carry; Cross-standard relations to the documents a corpus cites and
is cited by; Diachrony, which keeps editions distinct so an answer
names the edition that governs; Perception, which binds figures and
visual content; Computation, which binds executable requirements; and
Instance and process, which carry the corpus into concrete cases.
Each rung is built
from primitive capabilities, and a corpus's state is stated in two
measures: the capability ceiling, defined as the highest consecutive
rung that passes witness-checked evaluation at sixty percent or
better, and the annealment index, the fraction of primitive tiers a
corpus has materialized. The product's own documentation renders the
ladder on this site as a staircase, where a plain-text corpus scores
two rungs of eighteen probes and an annealed corpus reaches the
computed rung.

The measures matter because they make claims testable. A corpus is
not "indexed" or "AI-ready"; it is at a stated rung, with a stated
ceiling, verified by witness checks a reviewer can rerun. The
annealment method is documented in full on this site.

## What an answer carries

An answer from the service is a structured object, not a paragraph.
It carries its citations as data: the publication, the edition, and
the clause each statement rests on, so the reader can open the source
at the requirement rather than at a document. It carries verification
results, because the passes that bound the corpus check what they
bound and record the outcome. And for conformance questions it
carries the verdict — the executed decision against the corpus's
machine-readable rules — together with the basis of that decision in
the same citation form. The streaming delivery of these objects is
part of the publisher contract, so a frontend renders the answer as
it is produced while the citations and the verdict arrive intact.

This is also the shape of the honesty the service offers. Where the
corpus does not support a statement, the answer does not invent a
citation; the contract states what was found, what was verified, and
what was executed, and the absence of a citation is legible as an
absence rather than as confidence.

## How the service works

The pipeline is stated in two halves. Ingestion runs six passes over
the authored corpus: provenance assembly, clause-boundary chunking,
contextual enrichment, typed units, terminology and bibliographic
binding, and the model plane that carries machine-readable
conformance rules. Serving runs seven stages: understanding the
question, retrieval, ranking over structure, vocabulary binding,
answering under contract, checking, and conformance by execution.
Each stage is gated, and the gates are the reason the answers carry
their citations and verdicts as data rather than as suggestions.

The witness checks give the gates their force. An annealment pass
does not simply assert that it bound structure; each binding is
checked against evidence a reviewer can inspect, the check is
recorded with the corpus, and the capability ceiling is computed
from the recorded results rather than from the pass's own report.
The discipline extends across editions: the diachrony rung keeps
each edition's clauses distinct, so an answer cites the edition that
governs the question rather than the edition that happened to be
ingested last, and a revision of a standard surfaces as a change in
what the corpus states rather than as a silent replacement.

The conformance half deserves its own statement, because it is the
part no retrieval stack provides. A conformance question is decided
by executing the machine-readable rules that the annealment passes
bound into the corpus, and the service returns a verdict with its
basis stated in clauses. A member asking whether a design meets a
requirement receives the executed result and the citations behind it,
not a paraphrase of the requirement.

## Three packages

The product ships as three packages under the `@konneal` scope, and
the division follows the deployment boundary rather than the code
layout.

The engine, `@konneal/engine`, is a TypeScript serving Worker plus a
Python ingest command line interface that runs parse, embed, and
upsert over the corpus. The engine holds the stage-registry
retrieval, the answer contract, the verdict machinery, and the
provider-isolation ports — model runner, vector index, key-value
store, blobs, and runtime — so that an organization's choice of
model and storage stays behind interfaces. Konneal builds the
databases and serves the API; the publisher owns the content, the
profile, and the frontend.

The client, `@konneal/client`, defines the publisher-site contract:
the wire types of an answer, a streaming ask client, an
escape-first markdown renderer, citation chips, and Vue renderers,
together with a `konneal` command line interface. A publisher's
frontend speaks this contract to the engine, which is what keeps the
answers' citations, verification results, and verdicts intact on the
way to the reader.

The scaffolding tool, `@konneal/create-publisher`, turns an
organization's existing assets into a running deployment: it writes
the profile documents — the publisher's single edit surface, where
the corpus location, the audiences, and the service settings are
declared — alongside a ten-line Worker entry and the wiring for
Cloudflare, with the profile code generated from the declarations.

## Deployment

A standards organization deploys Konneal in one of two ways: as a
service operated by Ribose, or on its own infrastructure from the
open-source packages. The self-serve path is four steps: scaffold a
publisher from the organization's assets, declare the corpus and
generate the profile, ingest, and build and deploy. The deployment
is white-labeled throughout — the organization's name, brand, and
domains carry the service, and Konneal appears only as a Powered by
credit.

The profile is the heart of the self-serve path, and its design
carries the product's division of responsibility. Everything an
organization must decide — which publications constitute the corpus,
which audiences the service addresses, and how the service is
configured — is declared in the profile documents and nowhere else.
The scaffolding tool generates the profile from the organization's
existing assets, the ingest pipeline reads the declarations, and the
deployment's code is generated from the same source. An organization
therefore edits one surface to change what the service serves, and
the edit is reviewable in the organization's own version control,
because the profile is data rather than configuration scattered
across a codebase.

The audiences the service addresses follow the organization's own
structure. The secretariat answers member questions without queuing
them for expert time, because the corpus answers them with
citations. Members, laboratories, manufacturers, and assessors ask
their questions directly and receive clause-cited answers.
Technical committees see which clauses their members consult. The
digital team operates a deployment whose corpus, profile, and
frontend are declared data under the organization's control — and
whose provider choices, from the language model to the vector index,
sit behind the engine's isolation ports, so a change of provider is
a change of configuration rather than a change of architecture.

## The reference deployment

The reference deployment of Konneal is OIML SMART AI, the public
question-answering service of the International Organization of
Legal Metrology, serving the organization's authored corpus at
ai.oimlsmart.org. The suite it belongs to states the division of
labor this product line exists for: publications authored in
Metanorma, modelled in Primmel, and served by Konneal — each stage
producing the structure the next consumes, from source documents to
cited answers. The suite is worth reading as one architecture:
Metanorma produces editions whose clauses are addressable because
the documents are structured at authoring time; Primmel carries the
models that the publications' requirements resolve against; and
Konneal binds both into a corpus a machine can traverse, compute,
and cite. An organization that adopts the suite adopts one
declaration path from authored document to served answer, and an
organization that adopts Konneal alone still receives every benefit
its own corpus's current rung supports.

The product's own lineage follows the same architecture. The konneal
organization was established in September 2026, when the engine, the
client, and the scaffolding tool were separated into their own
packages; the engine was extracted from the reference deployment
that preceded it, which is why the serving stages and the answer
contract carry the marks of a service that answered real member
questions before it was packaged for other organizations.

## Availability

Konneal is open-source software under the BSD 3-Clause license
across all packages. The engine publishes on npm as
`@konneal/engine`, the client as `@konneal/client`, and the
scaffolding tool as `@konneal/create-publisher`, with the ingest
command line interface installed from the engine repository over
pip; an organization adopting the self-serve path therefore installs
published packages at every step, with no component of the service
available only to its operator. The documentation on this site covers the annealment method,
the pipeline and its gates, the publisher contract, and the
four-step self-serve deployment, and the packages are developed in
the open under the konneal organization, where the engine, the
client, and the scaffolding tool each carry their own README, their
own release line, and their own issue tracker.

A standards organization's publications are the asset its members
consult daily; Konneal is the service that lets them be asked
directly, with every answer citing its clause and every conformance
question answered by execution. The method behind that service is
measurable at every step — a corpus sits at a stated rung of the
ladder, an answer carries its citations as data, and a verdict
carries the execution that produced it — which is what the phrase
knowledge annealment names: knowledge bound into structure until a
machine can be trusted with it, and a reader can check everything
the machine concludes.

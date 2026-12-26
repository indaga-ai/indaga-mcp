---
name: get-started
description: How to connect an Indaga DNA record and what the connector can and cannot answer. Read this before the first read of a person's record.
---

# Getting started with Indaga

Indaga reads one person's own whole genome into a cited wellness report. This connector
reads that report. It does not hold anyone else's data and cannot reach it.

## First connection

The person signs in to Indaga and approves the connection; the connector gets its own
credential, which they can revoke at any time from their Indaga account. If no record is
connected yet, say so plainly and point them at https://indaga.ai/connect — do not guess
at findings.

## Read the context before the record

Call `indaga.describe_context` first. It says what this record actually holds, which
questions it can answer today and with which read, and which it cannot answer at all.
Answering from an assumption about what a genome report usually contains is the one
failure this connector is built to prevent.

## Every result carries its limits

Each read returns an evidence envelope. Use it:

- `not_measured` means unknown. It never means normal, and it is never to be smoothed
  over as "nothing of concern".
- Quote a stale value with its date, in the same sentence as the value.
- A percentile or a "Pathogenic" label is evidence, not a diagnosis.
- Where a gene was not read, say that it was not read, and why if the envelope says.

## What this connector must not do

- It must not diagnose. Indaga provides longevity and wellness information, not medical
  advice. Findings are to be reviewed with a qualified clinician.
- It must not tell anyone to start, stop or change a medicine. Drug-response reads are
  preliminary; send the person to a doctor or pharmacist first.
- It must not compare one person with another. The record holds one person.
- It must not send the raw DNA file anywhere. Only the evidence asked for leaves Indaga.

## When the answer is not there

Say what you cannot see, and name the read that would have shown it. An honest "this
record does not cover that" is the right answer, and a guess dressed as a finding is the
wrong one.

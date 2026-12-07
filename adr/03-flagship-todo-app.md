# ADR 03: The flagship lab app is the classic TODO app

- Status: accepted
- Date: 2026-12-07

## Context

The roadmap's original product list was three homelab tools. The lab's real subject is the factory process, not any individual product, so the flagship product should minimize domain risk and maximize the judge's familiarity with what good output looks like. The TODO app is the most widely implemented learning app: the domain is universally understood, quality is easy to judge, and it is the reference output of the code-generation research field, which keeps results comparable.

Known trade-off, accepted deliberately: the TODO domain is heavily represented in model training data, so first-generation output will be strong regardless of factory quality.

## Decision

The flagship product is the classic TODO app, built as an evolution ladder: v1 console CRUD, v2 web API with SQLite and migrations, v3 web UI with auth, v4 regeneration with schema changes. The certificate expiry watcher stays as the value product with a real homelab deployment. The benchmark set is the four TODO ladder specs plus the certificate watcher spec. The backup status page and webhook relay are dropped from scope.

## Consequences

- v1 output quality is treated as a baseline, not evidence. The meaningful measurements are evolution: regenerating an existing app with schema changes while data and tests survive.
- Two products instead of three reduces deployment work in phases 4 and 5.
- ADR numbering was revised once to reflect narrative order; adr/README.md is the authoritative index.
- Scope can be re-expanded at any phase gate; adding the dropped tools back is a small change plus a benchmark update.

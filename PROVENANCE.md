# Provenance: the canonical schema and Allium

Lex Balanus's source of truth is a versioned, typed canonical schema (JSON). This is set
out in the PRD, §6.1: "Canonical schema is the source of truth; Allium is a view."

Allium, the behavioural specification language
developed by JUXT, is used only as a render-and-validate view. Specifications are
rendered from the canonical schema into Allium and checked with Allium's own tools. No
Allium software is included in, or copied into, this repository or the Lex Balanus app.

`cross_regime_reporting.allium` is an original, illustrative worked example written in
Allium v3 syntax. It shows how four kinds of reporting "sludge" (redundant, duplicative,
conflicting and obsolete reporting) can be expressed as machine-checkable diagnostics,
using a single interest-rate swap reportable under both UK MiFIR and UK EMIR. It draws only
on those public regimes.

The project's earlier working name, "Lex-Allium", reflected this use of Allium. It appears
in the PRD and in `AGENTS.md`. JUXT has been aware of this work during its development.

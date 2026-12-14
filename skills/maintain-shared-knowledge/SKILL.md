---
name: maintain-shared-knowledge
description: Find an existing shared source before requesting a file again, or add and correct cross-project references in the knowledge folder.
---

# Find and maintain shared knowledge

Explain findings, ask questions, and report results in plain Persian in the user's chat. Preserve paths, source labels, and schema keys exactly.

## Find a source

Follow knowledge/index.md to the topic index, the description beside the source, and the resource itself. If needed, search descriptions and the external folders listed in the root index. Check period, units, version, and open questions against the request. Return the reference path to the project. Keep request-specific data in its own workspace.

## Add a source

When the user supplies a source for shared use or asks to retain one, search for an existing version first. Stage new material in _inbox/. Preserve the original when importing from another working folder. After inspecting the content, move the staged file to its topic and record the original name. Obtain the owner's approval before replacing existing evidence. Periodic files with the same structure may share a description.

## Describe the source

Use Dataset for tabular data, Reference for a document, and Playbook for a procedure. Maintain a Markdown description beside the file with a title, one-sentence summary, resource path relative to the knowledge root, tags, provenance, description generation time, and review status. Example using fictional data:

```yaml
---
type: Dataset
title: Weekly shopping list
description: Each row gives the quantity and total cost of one item.
resource: /shopping/shopping_week_01.csv
tags: [shopping]
status: draft
generated: { by: "assistant", at: "2026-01-08T10:00:00Z" }
sources: [{ id: file, resource: /shopping/shopping_week_01.csv }]
---
```

For tables, inspect the row grain, columns, types, units, sheets, header rows, totals, period, calendar, and codes with leading zeros. For documents, record version, language, and where to find important sections. Use synthetic examples. Record unknowns and claim human verification only after actual confirmation. On a substantive edit, update the generation time and reassess any earlier verification.

## Make the source discoverable

Link the description from the topic's index.md using a relative link. List the topic in the root index and record the dated change in log.md. Check links, resource paths, descriptions for new files, and remaining _inbox/ items. Run the bundle's own checker if available. Commit only permitted documentation to the knowledge repository. Keep private raw files off public repositories and external services. Report the reference path and open questions.

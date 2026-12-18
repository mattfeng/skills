---
name: cite
description: Make short Markdown references and footnote tags for sources, or add matching footnote definitions to a specified Markdown file.
---

# Cite

Apply this workflow when the user asks for a Markdown reference, citation, footnote tag, or footnote definition. Honor requests for short output and distinguish a linked reference from its footnote marker and definition.

## Workflow

1. Identify the source from the user's title, URL, metadata, and conversation context. Reuse already verified metadata; otherwise verify the title, author or issuing organization, publication year, and canonical URL against the original source or publisher. Prefer a DOI URL when available. Do not invent missing metadata or confuse an updated date with the original publication date.
2. Make a concise reference using the author surname or a recognizable organizational abbreviation, the full linked title, and publication year. Omit publisher, access date, summaries, and other bibliography fields unless requested or needed to distinguish sources. Preserve the destination's existing citation style.
3. Make a short, readable footnote identifier from the lowercase author surname or organizational abbreviation plus publication year, such as `nasem2018`. Reuse an existing identifier for the same source. If it conflicts with a different source in the destination, append a short distinguishing title word. If authorship or year is unavailable, use a short title-based identifier rather than inventing metadata.
4. Return only the requested form: a linked reference, a marker such as `[^nasem2018]`, or a definition beginning `[^nasem2018]:`. If the user asks only for the tag, return only the marker in inline code. Do not add a full bibliography or explanation unless requested.
5. When asked to add the citation to a file, inspect the actual destination and check file permissions and effective filesystem writability before editing, following repository rules. Check for an existing marker, definition, and source URL. Add or complete the matching definition in the existing footnotes area, or at the end of the file if none exists. Preserve unrelated content and existing identifiers; avoid duplicate definitions. Keep an existing in-text marker intact. Add a new marker only when the intended citation location is clear from the request or context; otherwise add the definition without attributing an arbitrary claim to the source.
6. Check that the marker and definition identifiers match, the identifier is not defined twice, and the saved reference preserves the verified title, year, and URL. Briefly report the destination when a file was edited.

## Forms

Linked reference:

```markdown
[NASEM, *Biodefense in the Age of Synthetic Biology* (2018)](https://doi.org/10.17226/24890)
```

Footnote marker:

```markdown
[^nasem2018]
```

Footnote definition:

```markdown
[^nasem2018]: NASEM, *[Biodefense in the Age of Synthetic Biology](https://doi.org/10.17226/24890)* (2018).
```


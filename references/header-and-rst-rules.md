# PEP Headers And reStructuredText Rules

Use this for detailed PEP 12 format reviews, header validation, and reStructuredText cleanup. Prefer the current local `peps/pep-0012.rst` and `peps/pep-0012/pep-NNNN.rst` when available.

Source snapshot: `python/peps` commit `63b05773e2b5e8355910df520e8cf319f70944be` from 2026-06-28.

## Header Order

PEPs begin with RFC 2822-style headers in this order. Optional fields should be removed when not applicable.

```text
PEP: <pep number>
Title: <pep title>
Author: <authors>
Sponsor: <sponsor>
PEP-Delegate: <delegate>
Discussions-To: <URL or Pending>
Status: <status>
Type: <type>
Topic: <topic>
Requires: <pep numbers>
Created: <DD-MMM-YYYY>
Python-Version: <X.Y>
Post-History: <dates/links or Pending>
Replaces: <pep number>
Superseded-By: <pep number>
Resolution: <URL>
```

Required by `check-peps.py`:

- `PEP`
- `Title`
- `Author`
- `Status`
- `Type`
- `Created`

PEP 1 treats `Discussions-To` and `Post-History` as normal preamble fields for published drafts; PEP 12 permits `Pending` while the thread is not yet created.

## Header Value Rules

- Filename: `pep-NNNN.rst` with four digits.
- `PEP:` value: numeric and not zero-padded.
- `Title:` 1-79 characters.
- `Author:` name first; optional email second in angle brackets. Continuation author lines end with commas except the last continuation.
- `Sponsor:` is needed if none of the authors are Python core developers.
- `Status:` one of `Draft`, `Active`, `Accepted`, `Provisional`, `Deferred`, `Rejected`, `Withdrawn`, `Final`, `Superseded`.
- `Type:` one of `Standards Track`, `Informational`, `Process`.
- `Topic:` if present, use valid topics such as `Governance`, `Packaging`, `Release`, or `Typing`; sort multiple topics lexicographically.
- `Requires`, `Replaces`, and `Superseded-By`: PEP numbers separated by comma-space.
- `Created:` and `Post-History` dates use `DD-MMM-YYYY` with English month abbreviations such as `29-Jun-2026`.
- `Python-Version:` uses `X.Y` or `X.Y.Z` without leading zeros.
- `Resolution:` should link directly to the relevant decision post when a PEP is Accepted, Rejected, or Withdrawn.

## PEP Template Sections

Use the official `peps/pep-0012/pep-NNNN.rst` template when possible. A typical Standards Track draft includes:

- Abstract
- Motivation
- Specification
- Rationale
- Backwards Compatibility
- Security Implications
- How to Teach This
- Reference Implementation
- Rejected Ideas
- Open Issues
- Acknowledgements
- Footnotes
- Change History
- Copyright

Adjust sections by PEP type and substance, but do not remove a section merely because it is inconvenient. Empty or irrelevant sections should be resolved before publication.

## General reST Rules

- Use UTF-8 `.rst` source. Do not use rendered HTML as a template.
- Keep ordinary lines within 79 columns except URLs and similar cases.
- Never use tab characters.
- Leave two blank lines before a new section heading after body text. One blank line is enough when a subsection immediately follows a heading.
- Start headings in column zero and use title case.
- Underline section headings with a repeated punctuation character at least as long as the title:
  - `=` for first-level headings.
  - `-` for second-level headings.
  - `'` for third-level headings.
- Avoid more than five heading levels; rewrite if the structure gets that deep.
- Paragraphs are left-aligned and separated by blank lines.
- Use double backticks for inline literals.
- Avoid TeX-style quotes using backticks; use normal quotes for prose.

## Links, PEPs, RFCs, And Footnotes

- Use `:pep:\`NNN\`` and `:rfc:\`NNN\`` roles for PEP and RFC references. Do not hardcode `peps.python.org/pep-...` or RFC URLs in body text.
- PEP numbers in prose are not zero-padded, and write `PEP 8`, not `PEP-8`.
- Avoid bare external URLs in the body. Link descriptive text instead.
- Prefer HTTPS links where available.
- Use inline anonymous links for one-off links: `` `text <https://example.com/>`__ ``.
- Use explicit hyperlink targets for repeated links and place them near the paragraph or in Footnotes.
- Use footnotes for notes, caveats, and offline sources; prefer regular hyperlinks for online resources.

## Lists, Blocks, Tables, Images

- Bullet items use `-`, `*`, or `+` followed by whitespace. Keep continuation paragraphs aligned with the item text.
- Enumerated lists may use `1.`, `(1)`, or `1)` styles; keep continuation indentation aligned.
- Literal blocks use `::` or `.. code-block:: language` and are indented by four spaces.
- Use `.. highlight:: language` near the top if most literal blocks use a non-Python language.
- Simple tables must have at least two columns.
- Images should be browser-friendly, optimized, readable in light and dark mode, and include meaningful `:alt:` text.

## Canonical Documentation

For final or historical PEPs whose canonical specification now lives elsewhere, use the relevant canonical directive between headers and the first section:

- `.. canonical-doc::`
- `.. canonical-pypa-spec::`
- `.. canonical-typing-spec::`

The directive argument may use intersphinx references or normal reST links.

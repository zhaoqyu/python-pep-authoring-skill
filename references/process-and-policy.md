# Official PEP Process And Policy

Summarize PEP workflow and policy from the official `python/peps` repository. Prefer current local files when working in a live checkout.

Source snapshot: `python/peps` commit `63b05773e2b5e8355910df520e8cf319f70944be` from 2026-06-28.

Primary sources:

- `peps/pep-0001.rst`
- `peps/pep-0012.rst`
- `CONTRIBUTING.rst`
- `README.rst`

## Purpose And Audience

- A PEP is a design document for the Python community. It proposes or records a major feature, process, environment change, informational guidance, or a coordinated design decision.
- A PEP should include a concise technical specification and rationale.
- The author is responsible for building community consensus and documenting important dissent.
- The usual primary audience is CPython core developers, the Steering Council, and developers of other Python implementations.

## PEP Types

- Standards Track: proposes a new Python feature, implementation, or interoperability standard.
- Informational: describes a design issue or guidelines but does not itself propose a feature or necessarily represent consensus.
- Process: proposes or describes a Python governance, development, tooling, or community process.

## Before Writing

- Keep each PEP focused on one key idea. Split broad proposals.
- Determine whether the idea is PEP-worthy. Smaller enhancements and bug fixes usually belong in the Python issue tracker instead.
- Discuss the idea first in the right public venue. Python Discourse Ideas is usually the default; Typing and Packaging have specialized categories.
- Develop at least a prototype reference implementation when possible, especially for Standards Track proposals.
- Identify a champion/author. If no author is a core developer, identify a sponsor. PEP editors and Typing Council members may be pre-approved sponsors in specific cases.

## Submission Workflow

- Fork `github.com/python/peps`.
- Create `peps/pep-NNNN.rst`, where `NNNN` is the next available number not used by a published or in-PR PEP unless an editor assigns one.
- Make the `PEP:` header match the filename number without zero padding.
- Set `Status: Draft`.
- Choose `Type: Standards Track`, `Informational`, or `Process`.
- Use the PEP 12 template and format.
- Add `.github/CODEOWNERS` entries for co-authors or sponsors who have write access to `python/peps`.
- Open a pull request against `python/peps` using the repository PR templates. Do not use the raw branch URL flow if it bypasses template selection.

## PEP Editor Review

PEP editors review structure and publication readiness, not final acceptance. They check that:

- the draft is sound and complete enough to publish;
- the title describes the content accurately;
- the file extension is `.rst`;
- authorship/sponsorship requirements are satisfied;
- relevant write-access co-authors or sponsors are in CODEOWNERS;
- obvious language defects and code-style problems are not present;
- referenced project support is backed by direct evidence;
- reStructuredText, lint, and rendered preview checks pass.

Publication as a Draft PEP is not acceptance of the proposal.

## Discussion And Resolution

- Once a PEP number is assigned and committed, create a canonical public discussion thread and update `Discussions-To`.
- Use the topic-appropriate venue. The PEPs category on Python Discourse is common; Typing and Packaging proposals may use their own categories.
- Add `Post-History` entries when new significant discussion threads are created.
- Final approval is by the Steering Council unless a PEP-Delegate is appointed.
- For typing PEPs, the Typing Council may provide a recommendation to the Steering Council.
- Pronouncements are generally posted to the PEPs category on Python Discourse.

## Statuses

Valid statuses are:

- Draft
- Active
- Accepted
- Provisional
- Deferred
- Rejected
- Withdrawn
- Final
- Superseded

Use these status ideas when reviewing:

- Draft PEPs are open for discussion and proposed modification.
- Accepted PEPs become Final when the reference implementation is complete and incorporated.
- Provisional means provisionally accepted but still gathering design and interface feedback.
- Deferred means no progress is being made; an editor can later return it to Draft.
- Rejected and Withdrawn preserve the historical record of proposals that did not proceed.
- Superseded indicates a later PEP replaced the original.
- Active is for Informational or Process PEPs that are ongoing rather than completed.

When a PEP is Accepted, Rejected, or Withdrawn, add or update `Resolution` with a direct decision link.

## Successful PEP Content

Look for these parts when drafting or reviewing:

- Preamble metadata headers.
- Abstract of about 200 words.
- Motivation explaining why the current specification, library, process, or ecosystem is inadequate.
- Specification detailed enough for interoperable implementations when applicable.
- Rationale explaining design decisions, alternatives, related work, consensus, and objections.
- Backwards Compatibility for incompatible changes and migration approach.
- Security Implications when relevant.
- How to Teach This for user-facing behavior or feature changes.
- Reference Implementation, including tests and docs where appropriate.
- Rejected Ideas, with reasons.
- Open Issues while still Draft.
- Acknowledgements when useful.
- Footnotes and link targets.
- Change History for major public revisions, newest first.
- Copyright/license section placing the PEP in the public domain or under CC0-1.0-Universal.

## Changing Existing PEPs

- Draft PEPs can be modified at the authors' discretion, with substantive changes normally discussed on the canonical thread.
- Accepted, Final, Rejected, Withdrawn, and Superseded PEPs are historical documents. Avoid major changes unless the PEP process calls for them.
- Formal documentation for final behavior should usually live in the Python docs, PyPA specs, typing specs, or another canonical place rather than in old PEP text.
- Active Informational and Process PEPs may be updated as practices change.
- If unsure, check with the PEP author, a PEP sponsor, or `@python/pep-editors`.

## Commit And PR Naming

- PEP content changes should include the PEP number in the commit summary and PR title, for example `PEP NNN: <summary>`.
- Rendering infrastructure changes use `Infra:`.
- Linting changes use `Lint:`.
- Repository-meta changes use `Meta:`.

## Contributor Requirements

- Contributors need to sign the PSF Contributor Agreement. The bot can prompt after PR creation.
- Interactions follow the PSF Code of Conduct.

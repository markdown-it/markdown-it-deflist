4.0.1 / 2026-12-28
------------------

- Publish to npm with provenance.


4.0.0 / 2026-07-27
------------------

- Move definition nesting tracking from `StateBlock` to `env`.
- Improve compatibility with Pandoc:
  - Apply compactness separately to each definition term.
  - Allow empty definitions and definition content starting on the next line.
  - Limit definition marker indentation to 3 spaces.
- Document known differences from Pandoc.


3.0.1 / 2026-05-24
------------------

- Correct lazy paragraph continuations, #11.


3.0.0 / 2023-12-05
------------------

- Rewrite to ESM.
- Remove `dist/` from repo (build on package publish).


2.1.0 / 2020-09-10
------------------

- Deps bump.
- Configs cleanup.
- Fixed #8.


2.0.3 / 2017-07-12
------------------

- Fix freezing on blockquotes inside definitions, #5.


2.0.2 / 2017-05-22
------------------

- Missed browser files rebuild in prev release.


2.0.1 / 2016-02-23
------------------

- Fixed tightness, #2.


2.0.0 / 2015-10-05
------------------

- Markdown-it 5.0.0 support. Use 1.x version for 4.x.


1.0.0 / 2015-03-12
------------------

- Markdown-it 4.0.0 support. Use previous version for 2.x-3.x.


0.1.0 / 2015-01-04
------------------

- First release.

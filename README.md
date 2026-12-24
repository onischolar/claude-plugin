# OniScholar

![OniScholar logo](.claude-plugin/icon.png)

**Reference management, rebuilt for AI agents.**

OniScholar rethinks the research library from the architecture up. The whole library is one clearly structured folder on your computer, with papers and notes, PDFs and manuscripts each in their place, so Claude can search, read, annotate and cite, with no MCP server to configure. Reading, writing, citing and typesetting come together in one app.

The plugin contains one Skill, `onischolar`, which teaches Claude to use the library folder on your computer and the `oni` command line that ships with OniScholar Desktop.

## What it does

- Searches your library, and imports papers by DOI, arXiv id, PMID or ISBN, or from PDF, BibTeX, RIS, EndNote and Zotero RDF files
- Reads PDF text with page numbers and writes evidence notes and tags back to your papers
- Renders citations and bibliographies in CSL styles such as APA, IEEE and GB/T 7714-2025, for Word, WPS or LaTeX
- Checks OniScholar manuscripts and typesets them to PDF

## Requirements

- [OniScholar Desktop](https://onischolar.com/desktop), free, on macOS 13 or later, or 64-bit Windows 10 or 11. Keep it open while Claude works.
- A Claude session that can run commands on that same computer, such as Claude Code. A cloud or web session cannot reach the library through `oni`.

An OniScholar account is optional.

## Install

In Claude Code:

```
/plugin install onischolar --marketplace onischolar/claude-plugin
```

## Use it

Ask in your own words, or call the Skill as `/onischolar:onischolar` in Claude Code.

- "Find the papers in my OniScholar library on attention and sustained reading, sorted by year."
- "Add DOI 10.1038/nature14539 to my OniScholar library and tag it deep-learning."
- "Read these three papers in my library and compare them in a table, with a page number for every claim."
- "Build an APA 7 reference list from the papers tagged thesis."
- "Check my OniScholar manuscript for citations without a source, then typeset it to PDF."

## What it runs, sends and changes

The plugin itself is Markdown instructions. It has no hooks, MCP servers or bundled programs, and collects nothing.

**Commands.** Claude runs `oni`, which talks to OniScholar Desktop on your computer at a loopback address. `oni` reads its own connection token from a file Desktop writes for you. Claude also reads and edits Markdown files in your library folder, by default `~/Documents/OniScholar`. Clear requests to edit the library are carried out without a second confirmation from the Skill; Claude's own permission prompts still apply. While Desktop is running it keeps earlier versions of papers and manuscripts, and deleted ones go to the library trash.

**Installing Desktop.** If Desktop is missing, Claude gives you the download link above.

**Data that leaves your computer.**

- Library text that Claude reads becomes part of your Claude conversation.
- Desktop sends identifiers or bibliographic details to public scholarly services to fill in records and find related papers and open-access PDFs. It downloads citation styles and templates that are not built in when they are first used.
- If you are signed in to an OniScholar account and Desktop's AI setting uses it, importing a PDF sends text and page images from it to OniScholar to read the citation details, at 10 credits per PDF read. Desktop can also be set to use your own AI key.
- Looking up journal rankings uses the OniScholar account when the journal has not been looked up before.
- Desktop checks for updates and has usage statistics, which you can turn off in its settings.

See the [privacy policy](https://onischolar.com/privacy) and [terms](https://onischolar.com/terms).

## Troubleshooting

- **Claude cannot find `oni`:** install OniScholar Desktop and open it once.
- **Claude cannot connect:** quit and reopen OniScholar Desktop, then ask again.
- **A paper has no page numbers:** its PDF may be missing or have no text layer. Claude labels that evidence as abstract-only or metadata-only.

More cases are in the [troubleshooting reference](skills/onischolar/references/troubleshooting.md).

## Support

- Questions and bugs: [GitHub issues](https://github.com/onischolar/onischolar/issues) or support@onischolar.com
- Security reports: support@onischolar.com with "Security" in the subject

Licensed under the MIT License. Copyright 2026 BunnyLabs LLC and contributors.

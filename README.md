# Notes

These are the plain-text sources for the technical notes and book summaries on [guif.re](https://guif.re/). The reading collection lives in [socialEngineering.txt](socialEngineering.txt). Technical notes are at the root and CTF write-ups are in [ctf/](ctf/). Some pages are kept for reference outside the main navigation. Check the date and applicable software version before using older technical examples.

## Writing a note

The files use the format parsed by [notes2html](https://github.com/guifre/notes2html).

```text
*My note*
First section
    An item with **emphasis**.
        A nested item.
    #diagram.png#
```

Keep the document title on the first line. Start section headings at the left margin, indent items by four spaces, and indent nested items by eight. Use `*My note*narrative` on the first line to render the body as paragraphs. An image reference such as `#diagram.png#` uses the site’s `/assets/` directory.

## Previewing a change

Run the converter on a clean checkout and use a separate output directory. Review the generated page and its headings before pushing. The website’s scheduled build reads this repository, so a push to the publishing branch can appear on the live site. Keep drafts outside the source directory used for previewing and publishing.

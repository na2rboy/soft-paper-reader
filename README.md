<!-- nnw-theme-identity:start -->
# Soft Paper Reader

A NetNewsWire theme by [na2rboy](https://github.com/na2rboy).
<!-- nnw-theme-identity:end -->

A calm reading theme for [NetNewsWire](https://netnewswire.com). It uses
[Soft Paper](https://github.com/nickmilo/soft-paper)'s colors: warm cream paper with
soft black text in light mode, and Catppuccin Frappé blue-grey in dark mode.

- One centered column of text at a comfortable line length.
- Article titles and headings in a serif (Source Serif 4 if you have it installed,
  otherwise New York or Georgia); body text in the system sans-serif.
- Headings colored rose, coral, teal, green and lavender, darkened so they're easy
  to read against the paper.
- Light and dark appearance follow the system setting automatically.
- Text size follows NetNewsWire's font size setting.
- In NetNewsWire 7.3 and later, an article's main image, audio or video appears
  above the text, and the rest of its attached media follows it.
- Footnotes open as popovers, including WordPress's own footnotes and the Modern
  Footnotes plugin, which NetNewsWire doesn't handle on its own, and Substack and
  WordPress footnotes synced through FreshRSS. Each footnote number stays on the
  line of the word it belongs to.
- Publisher layouts are tidied: wide WordPress images and captions stay in the
  column, WordPress and Ghost galleries become rows of tiles, Substack embedded
  posts and Ghost link previews become quiet cards, and web-only buttons and
  subscribe forms are hidden.
- Code boxes keep long lines whole, as code needs, but never hide them: a soft
  shadow marks an edge with more text beyond it, and on the Mac a slim scrollbar
  stays visible.
- Untitled posts, such as Mastodon posts, show the date in place of a title.

## Install

Download the ZIP from the [latest release](https://github.com/na2rboy/soft-paper-reader/releases/latest),
unzip it, and double-click `Soft Paper Reader.nnwtheme`. NetNewsWire asks whether to
add the theme; then choose it under **Settings → General → Article Theme**.

On a Mac, iPhone or iPad with NetNewsWire, you can instead paste this into Safari's
address bar, and NetNewsWire offers to add the theme:

```
netnewswire://theme/add?url=https%3A%2F%2Fgithub.com%2Fna2rboy%2Fsoft-paper-reader%2Freleases%2Flatest%2Fdownload%2FSoft.Paper.Reader.nnwtheme.zip
```

To build the ZIP yourself, run `npx nnw-theme@2 package` (Node.js required). It
writes the ZIP to `dist/`.

## Working on the theme

The theme is the `Soft Paper Reader.nnwtheme` folder. Almost all of the design
lives in `stylesheet.css`, with the colors as named variables at the top.
NetNewsWire 7.3 and later read `template7.3.html`, which adds the media tags;
older versions read `template.html`. Keep the two templates in step, including
the footnote script at the end of each.

`fixtures/` holds test articles modeled on WordPress, Ghost, Substack, Medium,
Mastodon, a podcast and Media RSS. The WordPress and Substack ones are also checked
as FreshRSS and Miniflux deliver them, and both require footnote numbers to stay
with their word. `showcase.toml` is a plain sample article with an original
illustration in `fixtures/media/`; the marketplace image,
`screenshots/theme-preview.png`, is made from it with
`npx nnw-theme@2 screenshot --fixture showcase --card --promote`.

```sh
npx nnw-theme@2 preview   # live preview gallery that rebuilds on save
npx nnw-theme@2 check     # test every light/dark, Mac/iPhone/iPad case and build the ZIP
npx nnw-theme@2 bump      # increase the version before a release
```

Releases are made from **Actions → Publish theme → Run workflow**. See
[AGENTS.md](AGENTS.md) for the rules coding agents follow in this repository.

## Credits

- Colors from [Soft Paper](https://github.com/nickmilo/soft-paper), the Obsidian
  theme by [Nick Milo](https://github.com/nickmilo), which builds on the
  [Rosé Pine Dawn](https://rosepinetheme.com) and
  [Catppuccin](https://catppuccin.com) palettes.
- Built with [nnw-theme](https://github.com/dave-atx/nnw-theme), starting from
  [netnewswire-theme-template](https://github.com/dave-atx/netnewswire-theme-template)
  by [dave-atx](https://github.com/dave-atx).

This is an independent project, not affiliated with or endorsed by NetNewsWire or
the authors above.

## License

The theme (`Soft Paper Reader.nnwtheme`) is released under 0BSD: anyone can use,
copy or change it for any purpose. The repository's workflows and agent files come
from the template and are Apache-2.0 (see [LICENSE](LICENSE)).

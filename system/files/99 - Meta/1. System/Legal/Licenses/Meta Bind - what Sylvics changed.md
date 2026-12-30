# Meta Bind 1.4.15: what Sylvics changed

Meta Bind is made by Moritz Jung and its contributors, under GPL-3.0: https://github.com/mProjectsCode/obsidian-meta-bind-plugin (version 1.4.15). Sylvics ships that release with one function changed in 2026. Everything else is the original. This change is under GPL-3.0 too.

The function is `toString()` of the class that holds a Markdown link. In the published version, an internal link is written with its whole path:

```text
if (this.internal) {
  const alias = this.alias ? `|${this.alias}` : '';
  return `${embed}[[${this.fullTarget()}${alias}]]`;
}
```

In Sylvics it is written with the name of the note, and without an alias that says the same:

```text
if (this.internal) {
  const base = this.fullTarget().split('/').pop().replace(/\.md(#.*)?$/, '$1');
  const alias = this.alias && this.alias !== base ? `|${this.alias}` : '';
  return `${embed}[[${base}${alias}]]`;
}
```

To go back to the published version, install Meta Bind from the community plugins of Obsidian.

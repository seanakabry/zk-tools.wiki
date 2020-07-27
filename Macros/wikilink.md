# Insert wikilink

[`wikilink.kmmacros`](https://raw.githubusercontent.com/seanakabry/zk-tools/master/kmmacros/wikilink.kmmacros)

Inserts a `[[wikilink]]` to a note identified using a list search.

With thanks to Zettelkasten.de forum users [kaidoh](https://forum.zettelkasten.de/discussion/176/quick-insertion-of-links-to-other-zettels-with-type-ahead-search-using-keyboard-maestro) and [Will](https://forum.zettelkasten.de/discussion/comment/2516/#Comment_2516) for their macros, and Stéphane Chazelas for [this StackExchange answer](https://unix.stackexchange.com/a/600270/424322).

## Invoked Shell Script

Compile a list of all notes:

```zsh
#!/usr/bin/env zsh -f
cd "$KMVAR_Instance_Notes_Directory"
print -rC1 -- **/*(N-om:t:r)
```

## Areas for Improvement

*	The list search ought to ignore diacritics (so that a search for "tokyo" matches "Tōkyō"). The list search is a function of a Keyboard Maestro action, however, so this may not be possible without substantially restructuring the macro.

## Changelog

| Version | Date | Changes |
| :------ | :--- | :------ |
| 1.01 | 2020-07-26 | List all notes recursively |
| 1.00 | 2020-07-26 | Initial commit |
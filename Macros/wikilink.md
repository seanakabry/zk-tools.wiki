# Insert wikilink

[`wikilink.kmmacros`](https://raw.githubusercontent.com/seanakabry/zk-tools/master/kmmacros/wikilink.kmmacros)

Inserts a `[[wikilink]]` to a note identified using a list search.

Given a target note `202007271447 Note Title.txt`, it will output: `[[202007271447 Note Title]]`

With thanks to Zettelkasten.de forum users [kaidoh](https://forum.zettelkasten.de/discussion/176/quick-insertion-of-links-to-other-zettels-with-type-ahead-search-using-keyboard-maestro) and [Will](https://forum.zettelkasten.de/discussion/comment/2516/#Comment_2516) for their macros, and Stéphane Chazelas for [this StackExchange answer](https://unix.stackexchange.com/a/600270/424322).

## Invoked Shell Script

Compile a list of all notes:

```zsh
#!/usr/bin/env zsh -f

cd "$KMVAR_Instance_Notes_Directory"
print -rC1 -- **/*(N-om:t:r)
```

## Changelog

| Version | Date | Changes |
| :------ | :--- | :------ |
| 1.01 | 2020-07-26 | List all notes recursively |
| 1.00 | 2020-07-26 | Initial commit |
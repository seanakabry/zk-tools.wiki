# Open file or folder by UID

[`open.kmmacros`](https://raw.githubusercontent.com/seanakabry/zk-tools/master/kmmacros/open.kmmacros)

Opens the file or folder with a name containing the currently selected text, optionally in a specified directory. The intended use case is a UID scheme for documents and folders outside the wiki/Zettelkästen; as such, the macro expects that only one file or folder will match the search string.

As an example, a daily/diary note might contain a line like:

```
*	[[Project Name]]: The table of sources has grown too large and unwieldy for Markdown. Moved it into a spreadsheet (202007071949).
```

Double-clicking the spreadsheet's UID and triggering the macro will open the spreadsheet in the default application for its filetype.

The scope of the search can be restricted by specifying a "Documents Directory" in the "Set Variable to Text" action at the head of the macro, highlighted yellow. This is useful, for example, if one has a backup volume mounted which contains a copy of the target file. If the search is not restricted to the directory containing the original, the macro may open the backup instead.

Links:

*	[Zettelkasten.de forum post for this macro](https://forum.zettelkasten.de/discussion/1235/km-macro-open-a-file-outside-the-zettelkasten-identified-by-a-uid)

## Invoked Shell Script

```zsh
# If a documents directory has been specified, restrict the scope of the search to it; else search everywhere.
if [[ "$KMVAR_Instance_Documents_Directory" ]]; then
	open "$(mdfind 'kMDItemFSName=="'"*$KMVAR_Instance_UID*"'"' -onlyin "$KMVAR_Instance_Documents_Directory" | head -n1)"
else
	open "$(mdfind 'kMDItemFSName=="'"*$KMVAR_Instance_UID*"'"' | head -n1)"
fi
```

## Areas for Improvement

*	If no match is found, the macro should abort and inform the user.
*	If more than one match is found, the macro should present the user with a list.

## Changelog

| Version | Date | Changes |
| :------ | :--- | :------ |
| 1.06 | 2020-07-27 | Allow restriction of scope of search |
| 1.05 | 2020-07-24 | Remove default triggers; use simpler macro names |
| 1.04 | 2020-07-23 | Fix quoting to account for spaces in KM variables |
| 1.03 | 2020-07-22 | Use `mdfind` in place of `find` |
| 1.02 | 2020-07-22 | Allow folders as well as files to be opened |
| 1.01 | 2020-07-17 | Use "Delete Past Clipboard" |
| 1.00 | 2020-07-07 | Initial commit |
# Commands

| Command | Target | Value | Description |
|---------|--------|-------|-------------|
| open | path/to/documentToTest.pdf | | open a pdf document file |
| close | | | close the document |
| capturePageScreenshot | page=x | path/to/image.png | |
| extractImages | page=x | path/to/folder | |
| showFormFields | | | |
| storeFieldAction | | | |
| type | name=partialFieldName | text | type the text in the given field |
| validate | path/to/file | | validate against PDF/A-1b |
| verifyNumberOfPages | int | | |
| verifyAuthor | text | | |
| verifyCreationDate | yyyy-MM-dd-hh-mm-ss | | |
| verifyFieldActionChecksum | name=partialFieldName | checksum ssh256 | |
| verifyFieldEmpty | name=partialFieldName | | |
| verifyFieldText | name=partialFieldName | | |
| verifyFieldScript | name=partial field name;action=c^f^k^v | | use the following values: calculate, format, keystroke, validate |
| verifySubject | text | | |
| verifyTitle | text | | |
| verifyText | | text | |
| verifyText | page=x | text | |
| verifyTextByArea | page=x;x=left;y=top;height=n;width=m | text | |
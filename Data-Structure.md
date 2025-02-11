## Barcode File

After a scanning tool/app scans the barcode it will return a string, this is called the barcode file. The barcode file has a combination of a header and one or more subfiles.

### Header

The header portion of the barcode file indicates to the decoder the file type, version, number of subfiles, and more. In version 1 of the specification the header has 8 fields, all versions after have 9 fields.

**Version 01**

| Field | Bytes | Field Name                         | Data Type                                                                        |
|-------|-------|------------------------------------|----------------------------------------------------------------------------------|
| 1     | 1     | Compliance Indicator               | [At sign (@)](https://www.ascii-code.com/64) Punctuation Symbol `"@"`            |
| 2     | 1     | Data Element Separator             | [Line Feed (␊)](https://www.ascii-code.com/10) Control Character `"\n"`          |
| 3     | 1     | Record Separator                   | [Record Separator (␞)](https://www.ascii-code.com/30) Control Character `"\x1e"` |
| 4     | 1     | Segment Terminator                 | [Carriage Return (␍)](https://www.ascii-code.com/13) Control Character `"\r"`    |
| 5     | 5     | File Type                          | 5 byte upper character string `"ANSI "`                                          |
| 6     | 6     | Issuer Identification Number (IIN) | 6-digit number                                                                   |
| 7     | 2     | AAMVA Version Number               | 2-digit number                                                                   |
| 8     | 2     | Number of Entries                  | 2-digit number                                                                   |

**Version 02+**

| Field | Bytes | Field Name                         | Data Type                                                                        |
|-------|-------|------------------------------------|----------------------------------------------------------------------------------|
| 1     | 1     | Compliance Indicator               | [At sign (@)](https://www.ascii-code.com/64) Punctuation Symbol `"@"`            |
| 2     | 1     | Data Element Separator             | [Line Feed (␊)](https://www.ascii-code.com/10) Control Character `"\n"`          |
| 3     | 1     | Record Separator                   | [Record Separator (␞)](https://www.ascii-code.com/30) Control Character `"\x1e"` |
| 4     | 1     | Segment Terminator                 | [Carriage Return (␍)](https://www.ascii-code.com/13) Control Character `"\r"`    |
| 5     | 5     | File Type                          | 5 byte upper character string `"ANSI "`                                          |
| 6     | 6     | Issuer Identification Number (IIN) | 6-digit number                                                                   |
| 7     | 2     | AAMVA Version Number               | 2-digit number                                                                   |
| 8     | 2     | Jurisdiction Version Number        | 2-digit number                                                                   |
| 9     | 2     | Number of Entries                  | 2-digit number                                                                   |

#### Compliance Indicator

The Compliance Indicator is the first character of the header and indicates the start of the file. It is always the At sign (`@`) ([ASCII Code 64](https://www.ascii-code.com/64)).

#### Data Element Separator

TODO

#### Record Separator

TODO

#### Segment Terminator

TODO

#### File Type

TODO

#### Issuer Identification Number (IIN)

TODO

#### AAMVA Version Number

TODO

#### Jurisdiction Version Number

TODO

#### Number of Entries

TODO

### Subfile Designator

TODO

### Subfile

TODO

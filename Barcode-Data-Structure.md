## Barcode File

After a scanning tool/app scans the barcode it will return a string, this is called the barcode file. The barcode file has a combination of a header and one or more subfiles.

### Header

The header portion of the barcode file indicates to the decoder the file type, version, number of subfiles, and more. In version 1 of the specification the header has 8 fields, all versions after have 9 fields.

**Version 1**

| Field | Bytes | Field Name                         |
|-------|-------|------------------------------------|
| 1     | 1     | Compliance Indicator               |
| 2     | 1     | Data Element Separator             |
| 3     | 1     | Record Separator                   |
| 4     | 1     | Segment Terminator                 |
| 5     | 5     | File Type                          |
| 6     | 6     | Issuer Identification Number (IIN) |
| 7     | 2     | AAMVA Version Number               |
| 8     | 2     | Number of Entries                  |

**Version 2+**

| Field | Bytes | Field Name                         |
|-------|-------|------------------------------------|
| 1     | 1     | Compliance Indicator               |
| 2     | 1     | Data Element Separator             |
| 3     | 1     | Record Separator                   |
| 4     | 1     | Segment Terminator                 |
| 5     | 5     | File Type                          |
| 6     | 6     | Issuer Identification Number (IIN) |
| 7     | 2     | AAMVA Version Number               |
| 8     | 2     | Jurisdiction Version Number        |
| 9     | 2     | Number of Entries                  |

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

#### Jurisdiction Version Number

TODO

#### Number of Entries

TODO


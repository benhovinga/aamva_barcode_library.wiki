After a scanning tool/app scans the barcode it will return a string, this is called the barcode file. The barcode file has a combination of a header and one or more subfiles.

**Example of a barcode file**

```
@\n\x1e\rANSI 636000100102DL00410278ZV03190008DLDAQT64235789\nDCSSAMPLE\nDDEN\nDACMICHAEL\nDDFN\nDADJOHN\nDDGN\nDCUJR\nDCAD\nDCBK\nDCDPH\nDBD06062019\nDBB06061986\nDBA12102024\nDBC1\nDAU068 in\nDAYBRO\nDAG2300 WEST BROAD STREET\nDAIRICHMOND\nDAJVA\nDAK232690000  \nDCF2424244747474786102204\nDCGUSA\nDCK123456789\nDDAF\nDDB06062018\nDDC06062020\nDDD1\rZVZVA01\r
```

## Header

The header portion of the barcode file indicates to the decoder the file type, version, number of subfiles, and more. Only in version 01 of the specification the header has 8 fields. Version 02 introduced the "Jurisdiction Version Number" field, increasing the number of fields to 9. All versions following have 9 fields.

All numbers must be [zero filled](https://csrc.nist.gov/glossary/term/zero_fill).

**Version 01**

| Field | Bytes | Field Name | Data Type |
|---|---|---|---|
| 1 | 1 | [Compliance Indicator](#compliance-indicator) | [At sign (@)](https://www.ascii-code.com/64) Punctuation Symbol `"@"` |
| 2 | 1 | [Data Element Separator](#data-element-separator) | [Line Feed (␊)](https://www.ascii-code.com/10) Control Character `"\n"` |
| 3 | 1 | [Record Separator](#record-separator) | [Record Separator (␞)](https://www.ascii-code.com/30) Control Character `"\x1e"` |
| 4 | 1 | [Segment Terminator](#segment-terminator) | [Carriage Return (␍)](https://www.ascii-code.com/13) Control Character `"\r"` |
| 5 | 5 | [File Type](#file-type) | 5 byte upper character string `"ANSI "` |
| 6 | 6 | [Issuer Identification Number (IIN)](#issuer-identification-number-iin) | 6-digit number |
| 7 | 2 | [AAMVA Version Number](#aamva-version-number) | 2-digit number |
| 8 | 2 | [Number of Entries](#number-of-entries) | 2-digit number |

**Version 02+**

| Field | Bytes | Field Name | Data Type |
|---|---|---|---|
| 1 | 1 | [Compliance Indicator](#compliance-indicator) | [At sign (@)](https://www.ascii-code.com/64) Punctuation Symbol `"@"` |
| 2 | 1 | [Data Element Separator](#data-element-separator) | [Line Feed (␊)](https://www.ascii-code.com/10) Control Character `"\n"` |
| 3 | 1 | [Record Separator](#record-separator) | [Record Separator (␞)](https://www.ascii-code.com/30) Control Character `"\x1e"` |
| 4 | 1 | [Segment Terminator](#segment-terminator) | [Carriage Return (␍)](https://www.ascii-code.com/13) Control Character `"\r"` |
| 5 | 5 | [File Type](#file-type) | 5 byte upper character string `"ANSI "` |
| 6 | 6 | [Issuer Identification Number (IIN)](#issuer-identification-number-iin) | 6-digit number |
| 7 | 2 | [AAMVA Version Number](#aamva-version-number) | 2-digit number |
| 8 | 2 | [Jurisdiction Version Number](#jurisdiction-version-number) | 2-digit number |
| 9 | 2 | [Number of Entries](#number-of-entries) | 2-digit number |

### Compliance Indicator

The _Compliance Indicator_ is the first byte of the header and indicates the start of the barcode file. The Compliance Indicator for this application is the At Sign (`"@"`) ([ASCII Code 64](https://www.ascii-code.com/64)).

### Data Element Separator

The _Data Element Separator_ is used to indicate that a new data element is to follow, and that the current field is terminated. Whenever a Data Element Separator is encountered (within a Subfile type which uses Data Element Separators), the next character(s) shall either be a Segment Terminator or shall define the contents of the next field according to the template of the specific Subfile. The Data Element Separator for this application is the Line Feed character (`“\n”`) ([ASCII Code 10](https://www.ascii-code.com/10)). The Data Element Separator is the second character of the header.

### Record Separator

The Record Separator for this application is the Record Separator character (`"\x1e"`) ([ASCII Code 30](https://www.ascii-code.com/30)). There is no special case defined for when this field will be used. It is recommended for future growth. The Record Separator is the third character of the header.

### Segment Terminator

The Segment Terminator is used to end Subfiles where Field Identifiers are employed. The Segment Terminator for this application is the Carriage Return character (`"\r"`) ([ASCII Code 13](https://www.ascii-code.com/13)). The Segment Terminator is the fourth character of the header.

### File Type

This is the designator that identifies the file as an AAMVA compliant format. The designator is defined as the 5 byte upper character string `“ANSI “`, with a blank space after the fourth character.

### Issuer Identification Number (IIN)

This number uniquely identifies the issuing jurisdiction. The full 6-digit IIN should be encoded.

A list of IIN's can be found on the [AAMVA website](https://www.aamva.org/identity/issuer-identification-numbers-(iin))

### AAMVA Version Number

This is a decimal value between 00 and 99 that specifies the version level of the PDF417 barcode format.

Version “0” and "00" is reserved for bar codes printed to the specification of the American Association of Motor Vehicle Administrators (AAMVA) prior to the adoption of the AAMVA DL/ID-2000 standard.

| Version | Design Document |
|---|---|
| 01 | AAMVA DL/ID-2000 standard |
| 02 | AAMVA Card Design Specification version 1.0, dated 09-2003 |
| 03 | AAMVA Card Design Specification version 2.0, dated 03-2005 |
| 04 | AAMVA Card Design Standard version 1.0, dated 07-2009 |
| 05 | AAMVA Card Design Standard version 1.0, dated 07-2010 |
| 06 | AAMVA Card Design Standard version 1.0, dated 07-2011 |
| 07 | AAMVA Card Design Standard version 1.0, dated 06-2012 |
| 08 | AAMVA Card Design Standard version 1.0, dated 08-2013 |
| 09 | AAMVA Card Design Standard version 1.0, dated 09-2016 |
| 10 | AAMVA Card Design Standard version 1.0, dated 10-2020 |
| 11 | [AAMVA Card Design Standard version 1.0, dated 06-2025](https://www.aamva.org/getmedia/81af105d-8b1b-45e1-aa46-f1800a259ed1/AAMVADLIDCardDesignStandard2025.pdf) (current) |

Should a need arise requiring major revision to the format, this field provides the means to accommodate additional revision.

> An independent archive of the previous Card Design Standards is available at: https://drive.proton.me/urls/81RZ8Y239R#HQTtOXA2pOGd

### Jurisdiction Version Number

This is a decimal value between 00 and 99 that specifies the jurisdiction version level of the PDF417 barcode format. Jurisdictions implement incremental changes to their barcodes, including new jurisdiction-specific data, compression algorithms for digitized images, digital signatures, or new truncation conventions used for names and addresses. Each change to the barcode format within each AAMVA version (above) must be noted, beginning with Jurisdiction Version 00.

### Number of Entries

This is a decimal value between “01 and 99” that specifies the number of different Subfile types that are contained in the barcode. This value defines the number of individual [subfile designators](#subfile-designator) that follow. All subfile designators follow one behind the other. The data related to the first subfile designator follows the last Subfile Designator.

### Header Example

Raw string: `@\n\x1e\rANSI 636000100002`

| Field                              | Value      |
|------------------------------------|------------|
| Compliance Indicator               | `"@"`      |
| Data Element Seperator             | `"\n"`     |
| Record Separator                   | `"\x1e"`   |
| Segment Terminator                 | `"\r"`     |
| File Type                          | `"ANSI "`  |
| Issuer Identification Number (IIN) | `"636000"` |
| AAMVA Version Number               | `"10"`     |
| Jurisdiction Version Number        | `"00"`     |
| Number of Entries                  | `"02"`     |


## Subfile Designator

| Field | Bytes | Field Name   | Data Type                     |
|-------|-------|--------------|-------------------------------|
| 1     | 2     | Subfile Type | 2 byte upper character string |
| 2     | 4     | Offset       | 4-digit number                |
| 3     | 4     | Length       | 4-digit number                |

### Subfile Type

This is the designator that identifies what type of data is contained in this portion of the file. The 2-character uppercase character field `“DL”` is the designator for DL subfile type, `“EN”` is the designator for EDL subfile type, and `“ID”` is the subfile type for non-DLs containing mandatory and optional data elements.

Jurisdictions may define a subfile to contain jurisdiction-specific information. These subfiles are designated with the first character of “Z” and the second character is the first letter of the jurisdiction's name. For example, `"ZC"` would be the designator for a California or Colorado jurisdiction-defined subfile; `"ZQ"` would be the designator for a Quebec jurisdiction-defined subfile. In the case of a jurisdiction-defined subfile that has a first letter that could be more than one jurisdiction (e.g. California, Colorado, Connecticut) then other data, like the IIN, must be examined to determine the jurisdiction.

**Example**: `"DL"`

### Offset

These bytes contain a 4 digit numeric value that specifies the number of bytes from the beginning of the barcode file to where the data related to the particular sub-file is located. The first byte (the compliance indicator) in the barcode file is located at offset 0.

**Example**: `"0041"`

### Length

These bytes contain a 4 digit numeric value that specifies the length of the Subfile in bytes. The segment terminator must be included in calculating the length of the subfile. Each subfile must begin with the two-character Subfile Type and these two characters must also be included in the length.

**Example**: `"0278"`

## Subfile

TODO

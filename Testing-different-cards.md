## Test Method

### v0.6-beta and earlier

Scanning was done using PDF417 scanner tool on my phone. The output string is copied to my laptop using airdrop where I paste it as the input to the program.

## Cards tested

| Test version | Card version | IIN (Jurisdiction) | Subfile Type | Issue Date | Success | Notes |
|---|---|---|---|---|---|---|
| 0.6-beta | 10 | 636016 (Newfoundland) | DL | 2025-02-03 | ✅ | No additional subfiles. |
| 0.6-beta | 10 | 000000 (N/A) | DL | 2017-10-17 | ✅ | Card is DND 404 [see note 1]. No additional subfiles. | 

### Notes

1. The DND 404 is a military drivers license for the Department of National Defence (Canada). The licence permits DND employees, CAF members and other approved and qualified drivers to operate specific DND vehicles. DND is not an [official jurisdiction](https://www.aamva.org/identity/issuer-identification-numbers-(iin)) so they set the IIN to 000000 on the cards they issue. [DAOD 3020-1, DND Vehicle Use for Ground Transport and Driver Licensing](https://www.canada.ca/en/department-national-defence/corporate/policies-standards/defence-administrative-orders-directives/3000-series/3020/3020-1-dnd-vehicle-use-for-ground-transport-and-driver-licensing.html) 

## Help me test

### Send me your barcode

Help me with my research into the AAMVA DL/ID Barcode standards. My goal is to test many different cards from different jurisdictions, and versions. Please email ben[at]hovinga[dot]ca a picture of your barcode. Ensure the barcode is clearly visible, without glair. Optional PGP encryption is supported with Proton Mail or using my [PGP Key](https://ben.hovinga.ca/contact/)

### Privacy

The barcode on your license contains personal information. I respect your right to privacy and will take every measure possible to prevent a leak of this information. ALL barcode images are encrypted at rest and saved offline. Excluding the table above, any data extracted from the barcode will NEVER be saved or collected into a database. Excluding the table above, the barcode image and data extracted from the barcode will NEVER be shared with anyone for any reason.
[pdfdataextract](README.md) / Exports

# pdfdataextract

## Table of contents

### Enumerations

- [VerbosityLevel](enums/verbositylevel.md)

### Classes

- [PageNumberOutline](classes/pagenumberoutline.md)
- [PdfData](classes/pdfdata.md)
- [PdfDataExtractor](classes/pdfdataextractor.md)
- [PdfReferenceOutline](classes/pdfreferenceoutline.md)
- [UrlOutline](classes/urloutline.md)

### Interfaces

- [Info](interfaces/info.md)
- [Metadata](interfaces/metadata.md)
- [Name](interfaces/name.md)
- [Outline](interfaces/outline.md)
- [Permissions](interfaces/permissions.md)

### Type aliases

- [PdfDataExtractorOptions](modules.md#pdfdataextractoroptions)
- [PdfDataGetOptions](modules.md#pdfdatagetoptions)
- [PdfDataOptions](modules.md#pdfdataoptions)

## Type aliases

### PdfDataExtractorOptions

Ƭ **PdfDataExtractorOptions**: `Object`

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `password?` | `string` | password for a password-protected PDF |
| `verbosity?` | [VerbosityLevel](enums/verbositylevel.md) | the logging level |

#### Defined in

[pdfdataextractor.ts:5](https://github.com/lublak/pdfdataextract/blob/cd6df39/src/pdfdataextractor.ts#L5)

___

### PdfDataGetOptions

Ƭ **PdfDataGetOptions**: `Object`

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `fingerprint?` | `boolean` | get fingerprint |
| `info?` | `boolean` | get info |
| `metadata?` | `boolean` | get metadata |
| `outline?` | `boolean` | get outline |
| `pages?` | `boolean` | get number of pages |
| `permissions?` | `boolean` | get permissions |
| `text?` | `boolean` | get text of each page |

#### Defined in

[pdfdata.ts:4](https://github.com/lublak/pdfdataextract/blob/cd6df39/src/pdfdata.ts#L4)

___

### PdfDataOptions

Ƭ **PdfDataOptions**: `Object`

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `get?` | [PdfDataGetOptions](modules.md#pdfdatagetoptions) | options to enable or disable parsing methods |
| `max?` | `number` | the number of pages to be read  **`deprecated`** use pages instead |
| `pages?` | `number` \| `number`[] \| (`pageNumber`: `number`) => `boolean` | can either be the number of pages to be read, a number array with the exact pages (sorted by page number) or a filter function (return true to parse the page) not used if get.pages is false |
| `password?` | `string` | password for a password-protected PDF |
| `sort?` | `boolean` | sort the text by text coordinates |
| `verbosity?` | [VerbosityLevel](enums/verbositylevel.md) | the logging level |

#### Defined in

[pdfdata.ts:49](https://github.com/lublak/pdfdataextract/blob/cd6df39/src/pdfdata.ts#L49)

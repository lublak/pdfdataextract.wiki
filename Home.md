## Table of contents

### Enumerations

- [VerbosityLevel](../wiki/Enumeration-VerbosityLevel)

### Classes

- [PageNumberOutline](../wiki/Class-PageNumberOutline)
- [PdfData](../wiki/Class-PdfData)
- [PdfDataExtractor](../wiki/Class-PdfDataExtractor)
- [PdfReferenceOutline](../wiki/Class-PdfReferenceOutline)
- [UrlOutline](../wiki/Class-UrlOutline)

### Interfaces

- [Info](../wiki/Interface-Info)
- [Metadata](../wiki/Interface-Metadata)
- [Name](../wiki/Interface-Name)
- [Outline](../wiki/Interface-Outline)
- [Permissions](../wiki/Interface-Permissions)

### Type aliases

- [PdfDataExtractorOptions](../wiki/Home#pdfdataextractoroptions)
- [PdfDataGetOptions](../wiki/Home#pdfdatagetoptions)
- [PdfDataOptions](../wiki/Home#pdfdataoptions)

## Type aliases

### PdfDataExtractorOptions

Ƭ **PdfDataExtractorOptions**: `Object`

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `password?` | `string` | password for a password-protected PDF |
| `verbosity?` | [VerbosityLevel](../wiki/Enumeration-VerbosityLevel) | the logging level |

#### Defined in

[pdfdataextractor.ts:5](https://github.com/lublak/pdfdataextract/blob/baa98da/src/pdfdataextractor.ts#L5)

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

[pdfdata.ts:4](https://github.com/lublak/pdfdataextract/blob/baa98da/src/pdfdata.ts#L4)

___

### PdfDataOptions

Ƭ **PdfDataOptions**: `Object`

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `get?` | [PdfDataGetOptions](../wiki/Home#pdfdatagetoptions) | options to enable or disable parsing methods |
| `max?` | `number` | the number of pages to be read  **`deprecated`** use pages instead |
| `pages?` | `number` \| `number`[] \| (`pageNumber`: `number`) => `boolean` | can either be the number of pages to be read, a number array with the exact pages (sorted by page number) or a filter function (return true to parse the page) not used if get.pages is false |
| `password?` | `string` | password for a password-protected PDF |
| `sort?` | `boolean` | sort the text by text coordinates |
| `verbosity?` | [VerbosityLevel](../wiki/Enumeration-VerbosityLevel) | the logging level |

#### Defined in

[pdfdata.ts:49](https://github.com/lublak/pdfdataextract/blob/baa98da/src/pdfdata.ts#L49)

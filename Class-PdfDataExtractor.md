the extractor for the data of the pdf

## Table of contents

### Constructors

- [constructor](../wiki/Class-PdfDataExtractor#constructor)

### Properties

- [pdf\_document](../wiki/Class-PdfDataExtractor#pdf_document)

### Accessors

- [fingerprint](../wiki/Class-PdfDataExtractor#fingerprint)
- [pages](../wiki/Class-PdfDataExtractor#pages)

### Methods

- [close](../wiki/Class-PdfDataExtractor#close)
- [getMetadata](../wiki/Class-PdfDataExtractor#getmetadata)
- [getOutline](../wiki/Class-PdfDataExtractor#getoutline)
- [getPermissions](../wiki/Class-PdfDataExtractor#getpermissions)
- [getText](../wiki/Class-PdfDataExtractor#gettext)
- [get](../wiki/Class-PdfDataExtractor#get)

## Constructors

### constructor

• `Private` **new PdfDataExtractor**(`pdf_document`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `pdf_document` | `PDFDocumentProxy` |

#### Defined in

[pdfdataextractor.ts:137](https://github.com/lublak/pdfdataextract/blob/72c8d8c/src/pdfdataextractor.ts#L137)

## Properties

### pdf\_document

• `Private` `Readonly` **pdf\_document**: `PDFDocumentProxy`

#### Defined in

[pdfdataextractor.ts:137](https://github.com/lublak/pdfdataextract/blob/72c8d8c/src/pdfdataextractor.ts#L137)

## Accessors

### fingerprint

• `get` **fingerprint**(): `string`

get the fingerprint

#### Returns

`string`

the fingerprint

#### Defined in

[pdfdataextractor.ts:166](https://github.com/lublak/pdfdataextract/blob/72c8d8c/src/pdfdataextractor.ts#L166)

___

### pages

• `get` **pages**(): `number`

get the number of pages

#### Returns

`number`

the number of pages

#### Defined in

[pdfdataextractor.ts:175](https://github.com/lublak/pdfdataextract/blob/72c8d8c/src/pdfdataextractor.ts#L175)

## Methods

### close

▸ **close**(): `Promise`<void\>

close the extractor

#### Returns

`Promise`<void\>

a promise that is resolved when destruction is completed

#### Defined in

[pdfdataextractor.ts:268](https://github.com/lublak/pdfdataextract/blob/72c8d8c/src/pdfdataextractor.ts#L268)

___

### getMetadata

▸ **getMetadata**(): `Promise`<``null`` \| { `info`: [Info](../wiki/Interface-Info) ; `metadata`: [Metadata](../wiki/Interface-Metadata)  }\>

get the metadata

#### Returns

`Promise`<``null`` \| { `info`: [Info](../wiki/Interface-Info) ; `metadata`: [Metadata](../wiki/Interface-Metadata)  }\>

| null>} a promise that is resolved with a {{ info: Info; metadata: Metadata; } | null} object with information from the metadata section

#### Defined in

[pdfdataextractor.ts:259](https://github.com/lublak/pdfdataextract/blob/72c8d8c/src/pdfdataextractor.ts#L259)

___

### getOutline

▸ **getOutline**(): `Promise`<``null`` \| [Outline](../wiki/Interface-Outline)[]\>

get the outline/bookmarks

#### Returns

`Promise`<``null`` \| [Outline](../wiki/Interface-Outline)[]\>

a promise that is resolved with a {Outline[]} array with information from the tree outline

#### Defined in

[pdfdataextractor.ts:248](https://github.com/lublak/pdfdataextract/blob/72c8d8c/src/pdfdataextractor.ts#L248)

___

### getPermissions

▸ **getPermissions**(): `Promise`<``null`` \| [Permissions](../wiki/Interface-Permissions)\>

get the permission flags

#### Returns

`Promise`<``null`` \| [Permissions](../wiki/Interface-Permissions)\>

a promise that is resolved with a {Permissions | null} object that contains the permission flags for the PDF

#### Defined in

[pdfdataextractor.ts:184](https://github.com/lublak/pdfdataextract/blob/72c8d8c/src/pdfdataextractor.ts#L184)

___

### getText

▸ **getText**(`pages?`, `sort?`): `Promise`<string[]\>

get the text

#### Parameters

| Name | Type |
| :------ | :------ |
| `pages?` | `number` \| `number`[] \| (`pageNumber`: `number`) => `boolean` |
| `sort?` | `boolean` |

#### Returns

`Promise`<string[]\>

a promise that is resolved with a {string[]} array with the extracted text per page

#### Defined in

[pdfdataextractor.ts:207](https://github.com/lublak/pdfdataextract/blob/72c8d8c/src/pdfdataextractor.ts#L207)

___

### get

▸ `Static` **get**(`data`, `options?`): `Promise`<[PdfDataExtractor](../wiki/Class-PdfDataExtractor)\>

get the extractor for the data

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | `Uint8Array` | the binary data file |
| `options` | [PdfDataExtractorOptions](../wiki/Home#pdfdataextractoroptions) | - |

#### Returns

`Promise`<[PdfDataExtractor](../wiki/Class-PdfDataExtractor)\>

a promise that is resolved with a {PdfDataExtractor} object to pull the extracted data from

#### Defined in

[pdfdataextractor.ts:150](https://github.com/lublak/pdfdataextract/blob/72c8d8c/src/pdfdataextractor.ts#L150)

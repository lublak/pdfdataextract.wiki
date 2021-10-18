# Class: PdfDataExtractor

the extractor for the data of the pdf

## Table of contents

### Accessors

- [fingerprint](../wiki/PdfDataExtractor#fingerprint)
- [pages](../wiki/PdfDataExtractor#pages)

### Methods

- [close](../wiki/PdfDataExtractor#close)
- [getMetadata](../wiki/PdfDataExtractor#getmetadata)
- [getOutline](../wiki/PdfDataExtractor#getoutline)
- [getPageData](../wiki/PdfDataExtractor#getpagedata)
- [getPermissions](../wiki/PdfDataExtractor#getpermissions)
- [getText](../wiki/PdfDataExtractor#gettext)
- [get](../wiki/PdfDataExtractor#get)

## Accessors

### fingerprint

• `get` **fingerprint**(): `string`

get the fingerprint

#### Returns

`string`

the fingerprint

#### Defined in

[pdfdataextractor.ts:126](https://github.com/lublak/pdfdataextract/blob/39efe88/src/pdfdataextractor.ts#L126)

___

### pages

• `get` **pages**(): `number`

get the number of pages

#### Returns

`number`

the number of pages

#### Defined in

[pdfdataextractor.ts:135](https://github.com/lublak/pdfdataextract/blob/39efe88/src/pdfdataextractor.ts#L135)

## Methods

### close

▸ **close**(): `Promise`<`void`\>

close the extractor

#### Returns

`Promise`<`void`\>

a promise that is resolved when destruction is completed

#### Defined in

[pdfdataextractor.ts:240](https://github.com/lublak/pdfdataextract/blob/39efe88/src/pdfdataextractor.ts#L240)

___

### getMetadata

▸ **getMetadata**(): `Promise`<``null`` \| `MetadataInfo`\>

get the metadata

#### Returns

`Promise`<``null`` \| `MetadataInfo`\>

a promise that is resolved with a {MetadataInfo | null} object with information from the metadata section

#### Defined in

[pdfdataextractor.ts:231](https://github.com/lublak/pdfdataextract/blob/39efe88/src/pdfdataextractor.ts#L231)

___

### getOutline

▸ **getOutline**(): `Promise`<``null`` \| [`Outline`](../wiki/Outline)[]\>

get the outline/bookmarks

#### Returns

`Promise`<``null`` \| [`Outline`](../wiki/Outline)[]\>

a promise that is resolved with a {Outline[]} array with information from the tree outline

#### Defined in

[pdfdataextractor.ts:220](https://github.com/lublak/pdfdataextract/blob/39efe88/src/pdfdataextractor.ts#L220)

___

### getPageData

▸ **getPageData**(`pages?`): `Promise`<(``null`` \| `PdfPageData`)[]\>

get the text

#### Parameters

| Name | Type |
| :------ | :------ |
| `pages?` | `number` \| `number`[] \| (`pageNumber`: `number`) => `boolean` |

#### Returns

`Promise`<(``null`` \| `PdfPageData`)[]\>

a promise that is resolved with a {string[]} array with the extracted text per page

#### Defined in

[pdfdataextractor.ts:179](https://github.com/lublak/pdfdataextract/blob/39efe88/src/pdfdataextractor.ts#L179)

___

### getPermissions

▸ **getPermissions**(): `Promise`<``null`` \| [`Permissions`](../wiki/Permissions)\>

get the permission flags

#### Returns

`Promise`<``null`` \| [`Permissions`](../wiki/Permissions)\>

a promise that is resolved with a {Permissions | null} object that contains the permission flags for the PDF

#### Defined in

[pdfdataextractor.ts:144](https://github.com/lublak/pdfdataextract/blob/39efe88/src/pdfdataextractor.ts#L144)

___

### getText

▸ **getText**(`pages?`, `sort?`): `Promise`<`string`[]\>

get the text

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `pages?` | `number` \| `number`[] \| (`pageNumber`: `number`) => `boolean` | `undefined` |
| `sort` | `boolean` \| `Sort` | `false` |

#### Returns

`Promise`<`string`[]\>

a promise that is resolved with a {string[]} array with the extracted text per page

#### Defined in

[pdfdataextractor.ts:167](https://github.com/lublak/pdfdataextract/blob/39efe88/src/pdfdataextractor.ts#L167)

___

### get

▸ `Static` **get**(`data`, `options?`): `Promise`<[`PdfDataExtractor`](../wiki/PdfDataExtractor)\>

get the extractor for the data

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | `Uint8Array` | the binary data file |
| `options` | [`PdfDataExtractorOptions`](../wiki/Home#pdfdataextractoroptions) | - |

#### Returns

`Promise`<[`PdfDataExtractor`](../wiki/PdfDataExtractor)\>

a promise that is resolved with a {PdfDataExtractor} object to pull the extracted data from

#### Defined in

[pdfdataextractor.ts:110](https://github.com/lublak/pdfdataextract/blob/39efe88/src/pdfdataextractor.ts#L110)

# Class: PdfData

the data of the pdf

## Table of contents

### Properties

- [fingerprint](../wiki/PdfData#fingerprint)
- [info](../wiki/PdfData#info)
- [metadata](../wiki/PdfData#metadata)
- [outline](../wiki/PdfData#outline)
- [pages](../wiki/PdfData#pages)
- [permissions](../wiki/PdfData#permissions)
- [text](../wiki/PdfData#text)

### Methods

- [extract](../wiki/PdfData#extract)

## Properties

### fingerprint

• `Optional` `Readonly` **fingerprint**: `string`

the fingerprint

**`readonly`**

#### Defined in

[pdfdata.ts:118](https://github.com/lublak/pdfdataextract/blob/39efe88/src/pdfdata.ts#L118)

___

### info

• `Optional` `Readonly` **info**: [`Info`](../wiki/Info)

the informations/description

**`readonly`**

#### Defined in

[pdfdata.ts:132](https://github.com/lublak/pdfdataextract/blob/39efe88/src/pdfdata.ts#L132)

___

### metadata

• `Optional` `Readonly` **metadata**: [`Metadata`](../wiki/Metadata)

the metadata

**`readonly`**

#### Defined in

[pdfdata.ts:139](https://github.com/lublak/pdfdataextract/blob/39efe88/src/pdfdata.ts#L139)

___

### outline

• `Optional` `Readonly` **outline**: readonly [`Outline`](../wiki/Outline)[]

the outline/bookmarks

**`readonly`**

#### Defined in

[pdfdata.ts:125](https://github.com/lublak/pdfdataextract/blob/39efe88/src/pdfdata.ts#L125)

___

### pages

• `Optional` `Readonly` **pages**: `number`

the number of pages

**`readonly`**

#### Defined in

[pdfdata.ts:104](https://github.com/lublak/pdfdataextract/blob/39efe88/src/pdfdata.ts#L104)

___

### permissions

• `Optional` `Readonly` **permissions**: [`Permissions`](../wiki/Permissions)

the permission flags

**`readonly`**

#### Defined in

[pdfdata.ts:146](https://github.com/lublak/pdfdataextract/blob/39efe88/src/pdfdata.ts#L146)

___

### text

• `Optional` `Readonly` **text**: readonly `string`[]

extracted text per page

**`readonly`**

#### Defined in

[pdfdata.ts:111](https://github.com/lublak/pdfdataextract/blob/39efe88/src/pdfdata.ts#L111)

## Methods

### extract

▸ `Static` **extract**(`data`, `options?`): `Promise`<[`PdfData`](../wiki/PdfData)\>

get the data

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | `Uint8Array` | the binary data file |
| `options` | [`PdfDataOptions`](../wiki/Home#pdfdataoptions) | - |

#### Returns

`Promise`<[`PdfData`](../wiki/PdfData)\>

a promise that is resolved with a {PdfData} object with the extracted data

#### Defined in

[pdfdata.ts:165](https://github.com/lublak/pdfdataextract/blob/39efe88/src/pdfdata.ts#L165)

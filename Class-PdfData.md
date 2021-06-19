the data of the pdf

## Table of contents

### Constructors

- [constructor](../wiki/Class-PdfData#constructor)

### Properties

- [fingerprint](../wiki/Class-PdfData#fingerprint)
- [info](../wiki/Class-PdfData#info)
- [metadata](../wiki/Class-PdfData#metadata)
- [outline](../wiki/Class-PdfData#outline)
- [pages](../wiki/Class-PdfData#pages)
- [permissions](../wiki/Class-PdfData#permissions)
- [text](../wiki/Class-PdfData#text)

### Methods

- [extract](../wiki/Class-PdfData#extract)

## Constructors

### constructor

• `Private` **new PdfData**(`pages`, `text`, `fingerprint`, `outline`, `info`, `metadata`, `permissions`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `pages` | ``null`` \| `number` |
| `text` | ``null`` \| `string`[] |
| `fingerprint` | ``null`` \| `string` |
| `outline` | ``null`` \| [Outline](../wiki/Interface-Outline)[] |
| `info` | ``null`` \| [Info](../wiki/Interface-Info) |
| `metadata` | ``null`` \| [Metadata](../wiki/Interface-Metadata) |
| `permissions` | ``null`` \| [Permissions](../wiki/Interface-Permissions) |

#### Defined in

[pdfdata.ts:145](https://github.com/lublak/pdfdataextract/blob/72c8d8c/src/pdfdata.ts#L145)

## Properties

### fingerprint

• `Optional` `Readonly` **fingerprint**: `string`

the fingerprint

**`readonly`**

#### Defined in

[pdfdata.ts:117](https://github.com/lublak/pdfdataextract/blob/72c8d8c/src/pdfdata.ts#L117)

___

### info

• `Optional` `Readonly` **info**: [Info](../wiki/Interface-Info)

the informations/description

**`readonly`**

#### Defined in

[pdfdata.ts:131](https://github.com/lublak/pdfdataextract/blob/72c8d8c/src/pdfdata.ts#L131)

___

### metadata

• `Optional` `Readonly` **metadata**: [Metadata](../wiki/Interface-Metadata)

the metadata

**`readonly`**

#### Defined in

[pdfdata.ts:138](https://github.com/lublak/pdfdataextract/blob/72c8d8c/src/pdfdata.ts#L138)

___

### outline

• `Optional` `Readonly` **outline**: readonly [Outline](../wiki/Interface-Outline)[]

the outline/bookmarks

**`readonly`**

#### Defined in

[pdfdata.ts:124](https://github.com/lublak/pdfdataextract/blob/72c8d8c/src/pdfdata.ts#L124)

___

### pages

• `Optional` `Readonly` **pages**: `number`

the number of pages

**`readonly`**

#### Defined in

[pdfdata.ts:103](https://github.com/lublak/pdfdataextract/blob/72c8d8c/src/pdfdata.ts#L103)

___

### permissions

• `Optional` `Readonly` **permissions**: [Permissions](../wiki/Interface-Permissions)

the permission flags

**`readonly`**

#### Defined in

[pdfdata.ts:145](https://github.com/lublak/pdfdataextract/blob/72c8d8c/src/pdfdata.ts#L145)

___

### text

• `Optional` `Readonly` **text**: readonly `string`[]

extracted text per page

**`readonly`**

#### Defined in

[pdfdata.ts:110](https://github.com/lublak/pdfdataextract/blob/72c8d8c/src/pdfdata.ts#L110)

## Methods

### extract

▸ `Static` **extract**(`data`, `options?`): `Promise`<[PdfData](../wiki/Class-PdfData)\>

get the data

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | `Uint8Array` | the binary data file |
| `options` | [PdfDataOptions](../wiki/Home#pdfdataoptions) | - |

#### Returns

`Promise`<[PdfData](../wiki/Class-PdfData)\>

a promise that is resolved with a {PdfData} object with the extracted data

#### Defined in

[pdfdata.ts:164](https://github.com/lublak/pdfdataextract/blob/72c8d8c/src/pdfdata.ts#L164)

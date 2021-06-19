[pdfdataextract](../README.md) / [Exports](../modules.md) / PdfData

# Class: PdfData

the data of the pdf

## Table of contents

### Constructors

- [constructor](pdfdata.md#constructor)

### Properties

- [fingerprint](pdfdata.md#fingerprint)
- [info](pdfdata.md#info)
- [metadata](pdfdata.md#metadata)
- [outline](pdfdata.md#outline)
- [pages](pdfdata.md#pages)
- [permissions](pdfdata.md#permissions)
- [text](pdfdata.md#text)

### Methods

- [extract](pdfdata.md#extract)

## Constructors

### constructor

• `Private` **new PdfData**(`pages`, `text`, `fingerprint`, `outline`, `info`, `metadata`, `permissions`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `pages` | ``null`` \| `number` |
| `text` | ``null`` \| `string`[] |
| `fingerprint` | ``null`` \| `string` |
| `outline` | ``null`` \| [Outline](../interfaces/outline.md)[] |
| `info` | ``null`` \| [Info](../interfaces/info.md) |
| `metadata` | ``null`` \| [Metadata](../interfaces/metadata.md) |
| `permissions` | ``null`` \| [Permissions](../interfaces/permissions.md) |

#### Defined in

[pdfdata.ts:145](https://github.com/lublak/pdfdataextract/blob/cd6df39/src/pdfdata.ts#L145)

## Properties

### fingerprint

• `Optional` `Readonly` **fingerprint**: `string`

the fingerprint

**`readonly`**

#### Defined in

[pdfdata.ts:117](https://github.com/lublak/pdfdataextract/blob/cd6df39/src/pdfdata.ts#L117)

___

### info

• `Optional` `Readonly` **info**: [Info](../interfaces/info.md)

the informations/description

**`readonly`**

#### Defined in

[pdfdata.ts:131](https://github.com/lublak/pdfdataextract/blob/cd6df39/src/pdfdata.ts#L131)

___

### metadata

• `Optional` `Readonly` **metadata**: [Metadata](../interfaces/metadata.md)

the metadata

**`readonly`**

#### Defined in

[pdfdata.ts:138](https://github.com/lublak/pdfdataextract/blob/cd6df39/src/pdfdata.ts#L138)

___

### outline

• `Optional` `Readonly` **outline**: readonly [Outline](../interfaces/outline.md)[]

the outline/bookmarks

**`readonly`**

#### Defined in

[pdfdata.ts:124](https://github.com/lublak/pdfdataextract/blob/cd6df39/src/pdfdata.ts#L124)

___

### pages

• `Optional` `Readonly` **pages**: `number`

the number of pages

**`readonly`**

#### Defined in

[pdfdata.ts:103](https://github.com/lublak/pdfdataextract/blob/cd6df39/src/pdfdata.ts#L103)

___

### permissions

• `Optional` `Readonly` **permissions**: [Permissions](../interfaces/permissions.md)

the permission flags

**`readonly`**

#### Defined in

[pdfdata.ts:145](https://github.com/lublak/pdfdataextract/blob/cd6df39/src/pdfdata.ts#L145)

___

### text

• `Optional` `Readonly` **text**: readonly `string`[]

extracted text per page

**`readonly`**

#### Defined in

[pdfdata.ts:110](https://github.com/lublak/pdfdataextract/blob/cd6df39/src/pdfdata.ts#L110)

## Methods

### extract

▸ `Static` **extract**(`data`, `options?`): `Promise`<[PdfData](pdfdata.md)\>

get the data

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | `Uint8Array` | the binary data file |
| `options` | [PdfDataOptions](../modules.md#pdfdataoptions) | - |

#### Returns

`Promise`<[PdfData](pdfdata.md)\>

a promise that is resolved with a {PdfData} object with the extracted data

#### Defined in

[pdfdata.ts:164](https://github.com/lublak/pdfdataextract/blob/cd6df39/src/pdfdata.ts#L164)

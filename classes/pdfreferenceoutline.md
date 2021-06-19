[pdfdataextract](../README.md) / [Exports](../modules.md) / PdfReferenceOutline

# Class: PdfReferenceOutline

the outline which includes a reference to another pdf

## Implements

- [Outline](../interfaces/outline.md)

## Table of contents

### Constructors

- [constructor](pdfreferenceoutline.md#constructor)

### Properties

- [childs](pdfreferenceoutline.md#childs)
- [page](pdfreferenceoutline.md#page)
- [title](pdfreferenceoutline.md#title)
- [url](pdfreferenceoutline.md#url)

## Constructors

### constructor

• **new PdfReferenceOutline**(`title`, `url`, `page?`, `childs?`)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `title` | `string` | the title |
| `url` | `string` | the url to which the outline points |
| `page?` | `number` | the remote page number to which the outline points |
| `childs?` | readonly [Outline](../interfaces/outline.md)[] | - |

#### Defined in

[types.ts:280](https://github.com/lublak/pdfdataextract/blob/cd6df39/src/types.ts#L280)

## Properties

### childs

• `Optional` `Readonly` **childs**: readonly [Outline](../interfaces/outline.md)[]

the childrens

#### Implementation of

[Outline](../interfaces/outline.md).[childs](../interfaces/outline.md#childs)

___

### page

• `Optional` `Readonly` **page**: `number`

___

### title

• `Readonly` **title**: `string`

the title

#### Implementation of

[Outline](../interfaces/outline.md).[title](../interfaces/outline.md#title)

___

### url

• `Readonly` **url**: `string`

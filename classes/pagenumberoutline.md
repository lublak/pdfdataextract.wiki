[pdfdataextract](../README.md) / [Exports](../modules.md) / PageNumberOutline

# Class: PageNumberOutline

the outline which includes a page number

## Implements

- [Outline](../interfaces/outline.md)

## Table of contents

### Constructors

- [constructor](pagenumberoutline.md#constructor)

### Properties

- [childs](pagenumberoutline.md#childs)
- [page](pagenumberoutline.md#page)
- [title](pagenumberoutline.md#title)

## Constructors

### constructor

• **new PageNumberOutline**(`title`, `page`, `childs?`)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `title` | `string` | the title |
| `page` | `number` | the page number to which the outline points |
| `childs?` | readonly [Outline](../interfaces/outline.md)[] | - |

#### Defined in

[types.ts:264](https://github.com/lublak/pdfdataextract/blob/cd6df39/src/types.ts#L264)

## Properties

### childs

• `Optional` `Readonly` **childs**: readonly [Outline](../interfaces/outline.md)[]

the childrens

#### Implementation of

[Outline](../interfaces/outline.md).[childs](../interfaces/outline.md#childs)

___

### page

• `Readonly` **page**: `number`

___

### title

• `Readonly` **title**: `string`

the title

#### Implementation of

[Outline](../interfaces/outline.md).[title](../interfaces/outline.md#title)

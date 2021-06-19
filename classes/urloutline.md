[pdfdataextract](../README.md) / [Exports](../modules.md) / UrlOutline

# Class: UrlOutline

the outline which includes a url

## Implements

- [Outline](../interfaces/outline.md)

## Table of contents

### Constructors

- [constructor](urloutline.md#constructor)

### Properties

- [absolute](urloutline.md#absolute)
- [childs](urloutline.md#childs)
- [title](urloutline.md#title)
- [url](urloutline.md#url)

## Constructors

### constructor

• **new UrlOutline**(`title`, `url`, `absolute`, `childs?`)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `title` | `string` | the title |
| `url` | `string` | the url to which the outline points |
| `absolute` | `boolean` | if the url is absolute |
| `childs?` | readonly [Outline](../interfaces/outline.md)[] | - |

#### Defined in

[types.ts:245](https://github.com/lublak/pdfdataextract/blob/cd6df39/src/types.ts#L245)

## Properties

### absolute

• `Readonly` **absolute**: `boolean`

___

### childs

• `Optional` `Readonly` **childs**: readonly [Outline](../interfaces/outline.md)[]

the childrens

#### Implementation of

[Outline](../interfaces/outline.md).[childs](../interfaces/outline.md#childs)

___

### title

• `Readonly` **title**: `string`

the title

#### Implementation of

[Outline](../interfaces/outline.md).[title](../interfaces/outline.md#title)

___

### url

• `Readonly` **url**: `string`

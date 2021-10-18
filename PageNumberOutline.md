# Class: PageNumberOutline

the outline which includes a page number

## Implements

- [`Outline`](../wiki/Outline)

## Table of contents

### Constructors

- [constructor](../wiki/PageNumberOutline#constructor)

### Properties

- [childs](../wiki/PageNumberOutline#childs)
- [page](../wiki/PageNumberOutline#page)
- [title](../wiki/PageNumberOutline#title)

## Constructors

### constructor

• **new PageNumberOutline**(`title`, `page`, `childs?`)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `title` | `string` | the title |
| `page` | `number` | the page number to which the outline points |
| `childs?` | readonly [`Outline`](../wiki/Outline)[] | - |

#### Defined in

[types.ts:292](https://github.com/lublak/pdfdataextract/blob/39efe88/src/types.ts#L292)

## Properties

### childs

• `Optional` `Readonly` **childs**: readonly [`Outline`](../wiki/Outline)[]

the childrens

#### Implementation of

[Outline](../wiki/Outline).[childs](../wiki/Outline#childs)

___

### page

• `Readonly` **page**: `number`

___

### title

• `Readonly` **title**: `string`

the title

#### Implementation of

[Outline](../wiki/Outline).[title](../wiki/Outline#title)

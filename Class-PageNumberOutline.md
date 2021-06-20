the outline which includes a page number

## Implements

- [Outline](../wiki/Interface-Outline)

## Table of contents

### Constructors

- [constructor](../wiki/Class-PageNumberOutline#constructor)

### Properties

- [childs](../wiki/Class-PageNumberOutline#childs)
- [page](../wiki/Class-PageNumberOutline#page)
- [title](../wiki/Class-PageNumberOutline#title)

## Constructors

### constructor

• **new PageNumberOutline**(`title`, `page`, `childs?`)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `title` | `string` | the title |
| `page` | `number` | the page number to which the outline points |
| `childs?` | readonly [Outline](../wiki/Interface-Outline)[] | - |

#### Defined in

[types.ts:264](https://github.com/lublak/pdfdataextract/blob/24299d7/src/types.ts#L264)

## Properties

### childs

• `Optional` `Readonly` **childs**: readonly [Outline](../wiki/Interface-Outline)[]

the childrens

#### Implementation of

[Outline](../wiki/Interface-Outline).[childs](../wiki/Interface-Outline#childs)

___

### page

• `Readonly` **page**: `number`

___

### title

• `Readonly` **title**: `string`

the title

#### Implementation of

[Outline](../wiki/Interface-Outline).[title](../wiki/Interface-Outline#title)

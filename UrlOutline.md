# Class: UrlOutline

the outline which includes a url

## Implements

- [`Outline`](../wiki/Outline)

## Table of contents

### Constructors

- [constructor](../wiki/UrlOutline#constructor)

### Properties

- [absolute](../wiki/UrlOutline#absolute)
- [childs](../wiki/UrlOutline#childs)
- [title](../wiki/UrlOutline#title)
- [url](../wiki/UrlOutline#url)

## Constructors

### constructor

• **new UrlOutline**(`title`, `url`, `absolute`, `childs?`)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `title` | `string` | the title |
| `url` | `string` | the url to which the outline points |
| `absolute` | `boolean` | if the url is absolute |
| `childs?` | readonly [`Outline`](../wiki/Outline)[] | - |

#### Defined in

[types.ts:274](https://github.com/lublak/pdfdataextract/blob/39efe88/src/types.ts#L274)

## Properties

### absolute

• `Readonly` **absolute**: `boolean`

___

### childs

• `Optional` `Readonly` **childs**: readonly [`Outline`](../wiki/Outline)[]

the childrens

#### Implementation of

[Outline](../wiki/Outline).[childs](../wiki/Outline#childs)

___

### title

• `Readonly` **title**: `string`

the title

#### Implementation of

[Outline](../wiki/Outline).[title](../wiki/Outline#title)

___

### url

• `Readonly` **url**: `string`

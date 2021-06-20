the outline which includes a url

## Implements

- [Outline](../wiki/Interface-Outline)

## Table of contents

### Constructors

- [constructor](../wiki/Class-UrlOutline#constructor)

### Properties

- [absolute](../wiki/Class-UrlOutline#absolute)
- [childs](../wiki/Class-UrlOutline#childs)
- [title](../wiki/Class-UrlOutline#title)
- [url](../wiki/Class-UrlOutline#url)

## Constructors

### constructor

• **new UrlOutline**(`title`, `url`, `absolute`, `childs?`)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `title` | `string` | the title |
| `url` | `string` | the url to which the outline points |
| `absolute` | `boolean` | if the url is absolute |
| `childs?` | readonly [Outline](../wiki/Interface-Outline)[] | - |

#### Defined in

[types.ts:245](https://github.com/lublak/pdfdataextract/blob/24299d7/src/types.ts#L245)

## Properties

### absolute

• `Readonly` **absolute**: `boolean`

___

### childs

• `Optional` `Readonly` **childs**: readonly [Outline](../wiki/Interface-Outline)[]

the childrens

#### Implementation of

[Outline](../wiki/Interface-Outline).[childs](../wiki/Interface-Outline#childs)

___

### title

• `Readonly` **title**: `string`

the title

#### Implementation of

[Outline](../wiki/Interface-Outline).[title](../wiki/Interface-Outline#title)

___

### url

• `Readonly` **url**: `string`

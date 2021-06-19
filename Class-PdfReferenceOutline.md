the outline which includes a reference to another pdf

## Implements

- [Outline](../wiki/Interface-Outline)

## Table of contents

### Constructors

- [constructor](../wiki/Class-PdfReferenceOutline#constructor)

### Properties

- [childs](../wiki/Class-PdfReferenceOutline#childs)
- [page](../wiki/Class-PdfReferenceOutline#page)
- [title](../wiki/Class-PdfReferenceOutline#title)
- [url](../wiki/Class-PdfReferenceOutline#url)

## Constructors

### constructor

• **new PdfReferenceOutline**(`title`, `url`, `page?`, `childs?`)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `title` | `string` | the title |
| `url` | `string` | the url to which the outline points |
| `page?` | `number` | the remote page number to which the outline points |
| `childs?` | readonly [Outline](../wiki/Interface-Outline)[] | - |

#### Defined in

[types.ts:280](https://github.com/lublak/pdfdataextract/blob/d6276fa/src/types.ts#L280)

## Properties

### childs

• `Optional` `Readonly` **childs**: readonly [Outline](../wiki/Interface-Outline)[]

the childrens

#### Implementation of

[Outline](../wiki/Interface-Outline).[childs](../wiki/Interface-Outline#childs)

___

### page

• `Optional` `Readonly` **page**: `number`

___

### title

• `Readonly` **title**: `string`

the title

#### Implementation of

[Outline](../wiki/Interface-Outline).[title](../wiki/Interface-Outline#title)

___

### url

• `Readonly` **url**: `string`

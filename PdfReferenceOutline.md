# Class: PdfReferenceOutline

the outline which includes a reference to another pdf

## Implements

- [`Outline`](../wiki/Outline)

## Table of contents

### Constructors

- [constructor](../wiki/PdfReferenceOutline#constructor)

### Properties

- [childs](../wiki/PdfReferenceOutline#childs)
- [page](../wiki/PdfReferenceOutline#page)
- [title](../wiki/PdfReferenceOutline#title)
- [url](../wiki/PdfReferenceOutline#url)

## Constructors

### constructor

• **new PdfReferenceOutline**(`title`, `url`, `page?`, `childs?`)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `title` | `string` | the title |
| `url` | `string` | the url to which the outline points |
| `page?` | `number` | the remote page number to which the outline points |
| `childs?` | readonly [`Outline`](../wiki/Outline)[] | - |

#### Defined in

[types.ts:309](https://github.com/lublak/pdfdataextract/blob/39efe88/src/types.ts#L309)

## Properties

### childs

• `Optional` `Readonly` **childs**: readonly [`Outline`](../wiki/Outline)[]

the childrens

#### Implementation of

[Outline](../wiki/Outline).[childs](../wiki/Outline#childs)

___

### page

• `Optional` `Readonly` **page**: `number`

___

### title

• `Readonly` **title**: `string`

the title

#### Implementation of

[Outline](../wiki/Outline).[title](../wiki/Outline#title)

___

### url

• `Readonly` **url**: `string`

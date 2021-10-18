# Interface: Metadata

## Table of contents

### Methods

- [get](../wiki/Metadata#get)
- [getAll](../wiki/Metadata#getall)
- [getRaw](../wiki/Metadata#getraw)
- [has](../wiki/Metadata#has)

## Methods

### get

▸ **get**(`name`): `string` \| `string`[]

get data by name

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |

#### Returns

`string` \| `string`[]

the data

#### Defined in

[types.ts:100](https://github.com/lublak/pdfdataextract/blob/39efe88/src/types.ts#L100)

___

### getAll

▸ **getAll**(): `Object`

get all data

#### Returns

`Object`

all data

#### Defined in

[types.ts:106](https://github.com/lublak/pdfdataextract/blob/39efe88/src/types.ts#L106)

___

### getRaw

▸ **getRaw**(): `string`

get the raw metadata

#### Returns

`string`

the raw metadata

#### Defined in

[types.ts:94](https://github.com/lublak/pdfdataextract/blob/39efe88/src/types.ts#L94)

___

### has

▸ **has**(`name`): `boolean`

check whether data with the name are available

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |

#### Returns

`boolean`

if available then true is returned

#### Defined in

[types.ts:112](https://github.com/lublak/pdfdataextract/blob/39efe88/src/types.ts#L112)

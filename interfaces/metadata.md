[pdfdataextract](../README.md) / [Exports](../modules.md) / Metadata

# Interface: Metadata

## Table of contents

### Methods

- [get](metadata.md#get)
- [getAll](metadata.md#getall)
- [getRaw](metadata.md#getraw)
- [has](metadata.md#has)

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

[types.ts:89](https://github.com/lublak/pdfdataextract/blob/cd6df39/src/types.ts#L89)

___

### getAll

▸ **getAll**(): `Object`

get all data

#### Returns

`Object`

all data

#### Defined in

[types.ts:95](https://github.com/lublak/pdfdataextract/blob/cd6df39/src/types.ts#L95)

___

### getRaw

▸ **getRaw**(): `string`

get the raw metadata

#### Returns

`string`

the raw metadata

#### Defined in

[types.ts:83](https://github.com/lublak/pdfdataextract/blob/cd6df39/src/types.ts#L83)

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

[types.ts:101](https://github.com/lublak/pdfdataextract/blob/cd6df39/src/types.ts#L101)

# Class: DataBuilder<T\>

[data-builder](../wiki/data-builder).DataBuilder

## Type parameters

| Name |
| :------ |
| `T` |

## Table of contents

### Constructors

- [constructor](../wiki/data-builder.DataBuilder#constructor)

### Properties

- [thing](../wiki/data-builder.DataBuilder#thing)

### Methods

- [build](../wiki/data-builder.DataBuilder#build)
- [clone](../wiki/data-builder.DataBuilder#clone)
- [updateThing](../wiki/data-builder.DataBuilder#updatething)
- [with](../wiki/data-builder.DataBuilder#with)

## Constructors

### constructor

• `Protected` **new DataBuilder**<`T`\>(`thing`)

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `thing` | `T` |

#### Defined in

[data-builder.ts:25](https://github.com/MakerXStudio/ts-object-mother/blob/81e660e/src/data-builder.ts#L25)

## Properties

### thing

• `Protected` **thing**: `T`

## Methods

### build

▸ **build**(): `T`

#### Returns

`T`

#### Defined in

[data-builder.ts:38](https://github.com/MakerXStudio/ts-object-mother/blob/81e660e/src/data-builder.ts#L38)

___

### clone

▸ **clone**(): [`DataBuilder`](../wiki/data-builder.DataBuilder)<`T`\>

#### Returns

[`DataBuilder`](../wiki/data-builder.DataBuilder)<`T`\>

#### Defined in

[data-builder.ts:42](https://github.com/MakerXStudio/ts-object-mother/blob/81e660e/src/data-builder.ts#L42)

___

### updateThing

▸ `Protected` **updateThing**<`K`\>(`key`, `value`): [`DataBuilder`](../wiki/data-builder.DataBuilder)<`T`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends `string` \| `number` \| `symbol` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `key` | `K` |
| `value` | `T`[`K`] |

#### Returns

[`DataBuilder`](../wiki/data-builder.DataBuilder)<`T`\>

#### Defined in

[data-builder.ts:29](https://github.com/MakerXStudio/ts-object-mother/blob/81e660e/src/data-builder.ts#L29)

___

### with

▸ **with**<`K`\>(`key`, `value`): [`DataBuilder`](../wiki/data-builder.DataBuilder)<`T`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends `string` \| `number` \| `symbol` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `key` | `K` |
| `value` | `T`[`K`] |

#### Returns

[`DataBuilder`](../wiki/data-builder.DataBuilder)<`T`\>

#### Defined in

[data-builder.ts:34](https://github.com/MakerXStudio/ts-object-mother/blob/81e660e/src/data-builder.ts#L34)

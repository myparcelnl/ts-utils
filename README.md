# TypeScript Utilities

Small TypeScript helpers that MyParcel TypeScript projects share: type guards, utility types and functions. A project
that uses this package does not need its own copy of them.

[![npm](https://img.shields.io/npm/v/@myparcel-dev/ts-utils?labelColor=27272A&logoColor=FFFFFF&style=for-the-badge&color=CC3534&logo=npm)](https://www.npmjs.com/package/@myparcel-dev/ts-utils/)
[![Coverage Status](https://img.shields.io/codecov/c/github/myparcelnl/ts-utils?logo=codecov&style=for-the-badge)](https://codecov.io/gh/myparcelnl/ts-utils)

## Installation

**Using Yarn**

```bash
yarn add @myparcel-dev/ts-utils
```

**Using pnpm**

```bash
pnpm add @myparcel-dev/ts-utils
```

**Using npm**

```bash
npm install @myparcel-dev/ts-utils
```

> ⚠️ Note: You can install this package as a dev dependency if you only use the types.

## Contents

### [Type guards](src/type-guards)

#### [isEnumValue](src/type-guards/isEnumValue.ts)

Type guard for checking if a value is a key of the given enum.

```ts
import {isEnumValue} from '@myparcel-dev/ts-utils';

enum MyEnum {
  A = 'A',
  B = 'B',
}

const value = 'A';

if (isEnumValue(value, MyEnum)) {
  // value is of type MyEnum.A
}
```

#### [isInArray](src/type-guards/isInArray.ts)

Type guard which checks if given value is inside an array.

```ts
import {isInArray} from '@myparcel-dev/ts-utils';

const value = 'A'; // value is of type 'A'

isInArray(value, ['A', 'B']); // true
```

#### [isOfType](src/type-guards/isOfType.ts)

Type guard for checking if an object value is of a specific type by checking if a given K exists.

```ts
import {isOfType} from '@myparcel-dev/ts-utils';

interface BaseObject {
  a: string;
  b: number;
}

interface ObjectWithC extends BaseObject {
  c: string;
}

const value = {
  a: 'a',
  b: 1,
  c: 'c',
};

if (isOfType<ObjectWithC>(value, 'c')) {
  // value is of type ObjectWithC
}
```

### [Types](src/types)

#### [ArrayWithOneOrMore](src/types/arrayWithOneOrMore.ts)

An array that has at least one element.

```ts
import {type ArrayWithOneOrMore} from '@myparcel-dev/ts-utils';

const values: ArrayWithOneOrMore<string> = ['a']; // an empty array is a type error
```

#### [ExtractRecord](src/types/extractRecord.ts)

A record with only the keys whose values are assignable to the given type.

```ts
import {type ExtractRecord} from '@myparcel-dev/ts-utils';

type Result = ExtractRecord<{a: string; b: number; c: string}, string>; // {a: string; c: string}
```

#### [ExtractRecordKeys](src/types/extractRecordKeys.ts)

The keys of a record whose values are assignable to the given type.

```ts
import {type ExtractRecordKeys} from '@myparcel-dev/ts-utils';

type Result = ExtractRecordKeys<{a: string; b: number; c: string}, string>; // 'a' | 'c'
```

#### [MakeOptional](src/types/makeOptional.ts)

Makes the given key optional. Pass one key: with more keys, only one of them can be left out.

```ts
import {type MakeOptional} from '@myparcel-dev/ts-utils';

type Result = MakeOptional<{a: string; b: number}, 'a'>; // {a?: string; b: number}
```

#### [MakeRequired](src/types/makeRequired.ts)

Makes the given keys required.

```ts
import {type MakeRequired} from '@myparcel-dev/ts-utils';

type Result = MakeRequired<{a?: string; b?: number}, 'a'>; // {a: string; b?: number}
```

#### [Maybe](src/types/maybe.ts)

Allows `null` and `undefined` in addition to the type.

```ts
import {type Maybe} from '@myparcel-dev/ts-utils';

type Result = Maybe<string>; // string | null | undefined
```

#### [Newable](src/types/newable.ts)

A class that you can make an instance of with `new`.

```ts
import {type Newable} from '@myparcel-dev/ts-utils';

const create = (constructor: Newable<Date>): Date => new constructor();
```

#### [OneOrMore](src/types/oneOrMore.ts)

A single value or an array of values.

```ts
import {type OneOrMore} from '@myparcel-dev/ts-utils';

type Result = OneOrMore<string>; // string | string[]
```

#### [PromiseOr](src/types/promiseOr.ts)

A value or a promise of that value.

```ts
import {type PromiseOr} from '@myparcel-dev/ts-utils';

type Result = PromiseOr<string>; // string | Promise<string>
```

#### [ReadonlyOr](src/types/readonlyOr.ts)

A type or its readonly version.

```ts
import {type ReadonlyOr} from '@myparcel-dev/ts-utils';

type Result = ReadonlyOr<string[]>; // string[] | readonly string[]
```

#### [RecursivePartial](src/types/recursivePartial.ts)

Makes all properties of an object optional, also in nested objects.

```ts
import {type RecursivePartial} from '@myparcel-dev/ts-utils';

type Result = RecursivePartial<{a: {b: string}}>; // {a?: {b?: string}}
```

#### [RecursiveRequired](src/types/recursiveRequired.ts)

Makes all properties of an object required, also in nested objects.

```ts
import {type RecursiveRequired} from '@myparcel-dev/ts-utils';

type Result = RecursiveRequired<{a?: {b?: string}}>; // {a: {b: string}}
```

#### [Replace](src/types/replace.ts)

Gives the given keys another type.

```ts
import {type Replace} from '@myparcel-dev/ts-utils';

type Result = Replace<{a: string; b: number}, 'a', boolean>; // {a: boolean; b: number}
```

#### [RequireOnly](src/types/requireOnly.ts)

Makes the given keys required and all other keys optional.

```ts
import {type RequireOnly} from '@myparcel-dev/ts-utils';

type Result = RequireOnly<{a?: string; b: number}, 'a'>; // {a: string; b?: number}
```

#### [ResolvePromise](src/types/resolvePromise.ts)

The type that a promise resolves to.

```ts
import {type ResolvePromise} from '@myparcel-dev/ts-utils';

type Result = ResolvePromise<Promise<string>>; // string
```

#### [ReverseMap](src/types/reverseMap.ts)

Swaps the keys and the values of a map type.

```ts
import {type ReverseMap} from '@myparcel-dev/ts-utils';

type Result = ReverseMap<{a: 'x'; b: 'y'}>; // {x: 'a'; y: 'b'}
```

#### [ValueOf](src/types/valueOf.ts)

The values of a type.

```ts
import {type ValueOf} from '@myparcel-dev/ts-utils';

type Result = ValueOf<{a: 'x'; b: 'y'}>; // 'x' | 'y'
```

### [Utils](src/utils)

#### [asyncEvery](src/utils/asyncEvery.ts)

Returns true if every element in the array satisfies the provided predicate.

```ts
import {asyncEvery} from '@myparcel-dev/ts-utils';

await asyncEvery([1, 2, 3, 4, 5], async (value) => value > 0); // true
await asyncEvery([1, 2, 3, 4, 5], async (value) => value > 1); // false
```

#### [asyncSome](src/utils/asyncSome.ts)

Returns true if some element in the array satisfies the provided predicate.

```ts
import {asyncSome} from '@myparcel-dev/ts-utils';

await asyncSome([1, 2, 3, 4, 5], async (value) => value > 4); // true
await asyncSome([1, 2, 3, 4, 5], async (value) => value > 5); // false
```

#### [isUndefined](src/utils/isUndefined.ts)

Type guard which returns true if the given value is `undefined`.

```ts
import {isUndefined} from '@myparcel-dev/ts-utils';

const value: string | undefined = undefined;

if (isUndefined(value)) {
  // value is of type undefined
}
```

#### [objectIsEqual](src/utils/objectIsEqual.ts)

Returns true if two values have the same JSON. The order of the keys must be the same.

```ts
import {objectIsEqual} from '@myparcel-dev/ts-utils';

objectIsEqual({foo: 'bar'}, {foo: 'bar'}); // true
objectIsEqual({foo: 'bar'}, {foo: 'baz'}); // false
```

#### [partitionArray](src/utils/partitionArray.ts)

Splits an array in two: the items for which the predicate returns true, and the other items. Returns two empty arrays
for `null` or `undefined`.

```ts
import {partitionArray} from '@myparcel-dev/ts-utils';

partitionArray([1, 2, 3, 4, 5], (value) => value % 2 === 0); // [[2, 4], [1, 3, 5]]
```

#### [removePropertiesWith](src/utils/removePropertiesWith.ts)

Returns a copy of an object without the properties for which the predicate returns true.

```ts
import {removePropertiesWith} from '@myparcel-dev/ts-utils';

removePropertiesWith({one: 1, two: 2, three: 3}, (value) => value === 2); // {one: 1, three: 3}
```

#### [toArray](src/utils/toArray.ts)

Converts a value to an array. If the value is already an array, it will be returned as is.

```ts
import {toArray} from '@myparcel-dev/ts-utils';

toArray('plain value'); // ['plain value']

toArray(['already an array']); // ['already an array']
```

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) before you open an issue or a pull request.

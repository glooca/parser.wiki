# Decoder

```ts
type Decoder<T> = (data: Uint8Array, cursor?: Cursor) => Promise<T>;
```

# Encoder

```ts
type Encoder<T> = (data: T) => Promise<Uint8Array>;
```

# Coder

Describes the methods required for decoding and encoding

```ts
interface Coder <T> {
    decode: Decoder<T>;
    encode: Encoder<T>;
}
```

## Usage

```ts
const myData: MyData /* = ... */;
const myCoder: Coder<MyData> /* = ... */;
const encoded = await myCoder.encode(myData);
const decoded = await myCoder.decode(encoded);
// assertEqual(myData, decoded);
```

# CoderGenerator

```ts
type CoderGenerator<T, Y> = Coder<Y> | ((instance: Partial<T>) => Coder<Y> | void);
```

# CodingFormat

Describes the binary layout

```ts
type CodingFormat<T> = (
    register: <J extends keyof T>(
        coder: CoderGenerator<T, T[J]> | CoderGenerator<T, void>,
        name?: J
    ) => void
) => void;
```

## Usage

```ts
interface MyInterface {
  someProp: number;
  anotherProp: string;
}
const myInterfaceCodingFormat: CodingFormat<MyInterface> = (r) => {
  r(u32(), "someProp");
  r(pad(2));
  r(nullTermStr, "anotherProp");
};
```

# Endian

```ts
export enum Endian {
  Little,
  Big,
}
```

# Cursor

```ts
class Cursor {
  index: number;
  constructor(index?: number);
}
```

## Usage

```ts
const encoded = await myCoder.encode(myData);
const decoded = await myCoder.decode(encoded, new Cursor());
```

# pad

When encoding advances cursor `byteLength` bytes, when decoding returns a null byte array with length `byteLength`

```ts
function pad(byteLength: number): Coder<void>;
```

# raw

Reads `byteLength` bytes into a `Uint8Array`

```ts
function raw(byteLength: number): Coder<Uint8Array>;
```

# bool

Reads a byte as a boolean value 0x00 being false and 0x01 being true

```ts
const bool: Coder<boolean>;
```

# numbers

## u8

Reads a byte as an unsigned 8 bit integer

```ts
const u8: Coder<number>;
```

## u16

Reads 2 bytes as an unsigned 16 bit integer

```ts
const u16: Coder<number>;
```

## u32

Reads 4 bytes as an unsigned 32 bit integer

```ts
const u32: Coder<number>;
```

## i8

Reads a byte as a signed 8 bit integer

```ts
const i8: Coder<number>;
```

## i16

Reads 2 bytes as a signed 16 bit integer

```ts
const i16: Coder<number>;
```

## i32

Reads 4 bytes as a signed 32 bit integer

```ts
const i32: Coder<number>;
```

## f32

Reads 4 bytes as a 32 bit floating point number

```ts
const f32: Coder<number>;
```

## f64

Reads 8 bytes as a 64 bit floating point number

```ts
const f64: Coder<number>;
```

# arrays

## arr

Reads `length` amount of elements with the specified `coder`

When encoding `throws` if the data doesn't contain `length` elements

```ts
function arr<T>(length: number, coder: Coder<T>): Coder<T[]>;
```

## u8LenArr

Reads a [`u8`](#u8), then reads its number of specified coders as an array

```ts
const u8LenArr: <T>(coder: Coder<T>) => Coder<T[]>;
```

## u16LenArr

Reads a [`u16`](#u16), then reads its number of specified coders as an array

```ts
const u16LenArr: <T>(coder: Coder<T>) => Coder<T[]>;
```

## u32LenArr

Reads a [`u32`](#u32), then reads its number of specified coders as an array

```ts
const u32LenArr: <T>(coder: Coder<T>) => Coder<T[]>;
```

# strings

## str

Reads a fixed length string

```ts
function str(byteLength: number): Coder<string>;
```

## u8LenStr

Reads a [`u8`](#u8), then reads its number of bytes as string

```ts
const u8LenStr: Coder<string>;
```

## u16LenStr

Reads a [`u16`](#u16), then reads its number of bytes as string

```ts
const u16LenStr: Coder<string>;
```

## u32LenStr

Reads a [`u32`](#u32), then reads its number of bytes as string

```ts
const u32LenStr: Coder<string>;
```

## nullTermStr

Reads bytes until a null byte or the end of the data is reached as string

```ts
const nullTermStr: Coder<string>;
```

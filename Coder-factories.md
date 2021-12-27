# Creating your own coders

Besides implementing [`Coder<T>`](types#Coder) you can create coders with the following functions

# decoderFactory

Creates a [`Decoder<T>`](types#Decoder) for a given [`CodingFormat<T>`](types#CodingFormat)

```ts
function decoderFactory<T>(
    data: CodingFormat<T> | CoderList<T>
): Decoder<T>;
```

## Usage

```ts
const myCoder: Coder<MyInterface> = {
  decode: decoderFactory(myInterfaceCodingFormat),
  encode: encoderFactory(myInterfaceCodingFormat),
};
```

# typedDecoderFactory

Creates a [`Decoder<T>`](types#Decoder) for a given [`CodingFormat<T>`](types#CodingFormat)

Assigns the decoded value to a new object with type `type`

Note: [`typedCoderFactory`](#typedCoderFactory) uses this and [`encoderFactory`](#encoderFactory). Constructor is not needed when encoding.

```ts
function typedDecoderFactory<T>(
    type: new (...args: any) => T,
    data: CodingFormat<T> | CoderList<T>
): Decoder<T>;
```

## Usage

```ts
const myClassCodingFormat: CodingFormat<MyClass> = (r) => {
  r(nullTermStr, "param");
};
class MyClass implements Coder<MyClass> {
  param = "Hello, World!";
  decode = typedDecoderFactory(MyClass, myClassCodingFormat);
  encode = encoderFactory(myClassCodingFormat);
}
```

# encoderFactory

Creates an [`Encoder<T>`](types#Encoder) for a given [`CodingFormat<T>`](types#CodingFormat)

```ts
function encoderFactory<T>(data: CodingFormat<T> | CoderList<T>): Encoder<T>;
```

## Usage

See [`decoderFactory`](#decoderFactory)'s and [`typedDecoderFactory`](#typedDecoderFactory)'s usage

# coderFactory

Creates a [`Coder<T>`](types#Coder) for a given [`CodingFormat<T>`](types#CodingFormat)

```ts
function coderFactory<T>(format: CodingFormat<T>): Coder<T>;
```

## Usage

```ts
const myCoder = coderFactory(myInterfaceCodingFormat);
```

# typedCoderFactory

Creates a [`Coder<T>`](types#Coder) for a given [`CodingFormat<T>`](types#CodingFormat)

Assigns the decoded value to a new object with type `type`

Note: See [`typedDecoderFactory`](#typedDecoderFactory)'s usage if you want to implement Coder for a class

```ts
function typedCoderFactory<T>(
  type: new (...args: any) => T,
  format: CodingFormat<T>
): Coder<T>;
```

## Usage

```ts
const myCoder = typedCoderFactory(MyClass, myClassCodingFormat);
```

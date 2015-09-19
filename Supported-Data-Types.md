# Field Encoding

Namedtuple currently supports the following data types:

- Tuple (nested tuples)
- Strings
- Booleans
- Signed and unsigned 8-bit integers
- Signed and unsigned 16-bit integers
- Signed and unsigned 32-bit integers
- Signed and unsigned 64-bit integers
- 32 and 64-bit floating point numbers
- Timestamps (represented as nanoseconds UTC)

Arrays are also supported for each of the types shown above.

### Binary Representation

Every field is encoded with a type code, an optional length based on the field type and followed by the field data.

```
Field Type Code     - 1-uint8
Field Length        - Optional based on type code
Field Data          - Field content
```

## Type Codes

Type codes represent the type of a particular field. All current type codes are represented as a single unsigned byte.

#### Size Optimizations

Several optimizations were made in the design to facilitate smaller encodings at the cost of complexity in some cases.

- Integers, signed and unsigned, are encoded using the smallest number of bits which can accurately represent the number.
- Arrays are encoded similary to integers by storing the array length (number of elements) in the smallest unsigned integer which still accurately represents the number of elements in the array.
- Integers, floating-point numbers, timestamps and booleans do not require lengths. These types only have a type code followed by the data.

#### How to read the following tables

- *Name of Type Code* is simply that. This column describes the field type and encoding details.
- *Decimal Value* is the decimal representation of the type code. It is a single unsigned byte
- *Bytes of Content Length* is the number of bytes following the type code which describe how large the content is.
-- This column records the number of bytes needed to store the data or array length.

## Types

### Booleans
---

Booleans are represented as a single byte, the type code. They are the only type which do not also have field data along with the type code. The type code itself represents the boolean value.

| Name of Type Code        | Decimal Value | Hex Value | Bytes of Content Length |
|--------------------------|---------------|-----------|-------------------------|
| True                     |             1 |      0x01 |                     N/A |
| False                    |             2 |      0x02 |                     N/A |

### Boolean Arrays

Boolean arrays are simply an array of bytes with particular semantics. Each byte is a boolean value and any non zero byte is treated as `true`. All array types have a type code and the number of items in the array.

Depending on the number of elements in the array, the smallest unsigned integer is used to represent the length.

For instance, if there are only 200 elements in the list, a single unsigned byte can represent the full length of the array. If the array is 300 elements long, then the length must be stored in a 16-bit unsigned integer. All array types are encoded similarly.


| Name of Type Code        | Decimal Value | Hex Value | Bytes of Content Length |
|--------------------------|---------------|-----------|-------------------------|
| 8-bit Boolean Array      |             3 |       0x3 |                      1  |
| 16-bit Boolean Array     |             4 |       0x4 |                      2  |
| 32-bit Boolean Array     |             5 |       0x5 |                      4  |
| 64-bit Boolean Array     |             6 |       0x6 |                      8  |

### Signed and Unsigned integers
---

All integers, both signed and unsigned behave the same. They all have a type code and followed by the value. There is no need for field length.

Integers use this terminology:
- 8-bit - *Bytes*
- 16-bit - *Shorts*
- 32-bit - *Ints*
- 64-bit - *Longs*

As mentioned in the optimizations, integers are encoded to use the smallest possible size and still remain accurate. This is why there may be multiple type codes for the same integer bit-length.

For example, an unsigned 32-bit integer `32000` normally uses 4 bytes; however, in this case it can be stored in 2 bytes without losing any accuracy. So in order to save the 2 bytes, the 32-bit integer is stored as 2 bytes when encoded. When decoded, it should be changed back into a 32-bit integer.


| Name of Type Code     | Decimal Value | Hex Value | Value Range      |
|-----------------------|---------------|-----------|------------------|
| **Bytes**             |               |           | 8-bit            |
| Signed Byte           |             7 |      0x07 |                  |
| Unsigned Byte         |            12 |      0x0C |                  |
|                       |               |           |                  |
| **Shorts**            |               |           | 16-bit           |
| 8-bit Signed Short    |            17 |      0x11 | -2^7 < x < 2^7   |
| 16-bit Signed Short   |            18 |      0x12 |                  |
| 8-bit Unsigned Short  |            23 |      0x17 | < 2^8            |
| 16-bit Unsigned Short |            24 |      0x18 |                  |
|                       |               |           |                  |
| **Ints**              |               |           | 32-bit           |
| 8-bit Signed Int      |            29 |      0x1D | -2^7 < x < 2^7   |
| 16-bit Signed Int     |            30 |      0x1E | -2^15 < x < 2^15 |
| 32-bit Signed Int     |            31 |      0x1F |                  |
| 8-bit Unsigned Int    |            36 |      0x24 | < 2^8            |
| 16-bit Unsigned Int   |            37 |      0x25 | < 2^16           |
| 32-bit Unsigned Int   |            38 |      0x26 |                  |
|                       |               |           |                  |
| **Longs**             |               |           | 64-bit           |
| 8-bit Signed Long     |            43 |      0x2B | -2^7  < x < 2^7  |
| 16-bit Signed Long    |            44 |      0x2C | -2^15 < x < 2^15 |
| 32-bit Signed Long    |            45 |      0x2D | -2^31 < x < 2^31 |
| 64-bit Signed Long    |            46 |      0x2E |                  |
| 8-bit Unsigned Long   |            51 |      0x33 | < 2^8            |
| 16-bit Unsigned Long  |            52 |      0x34 | < 2^16           |
| 32-bit Unsigned Long  |            53 |      0x35 | < 2^32           |
| 64-bit Unsigned Long  |            54 |      0x36 |                  |


### Signed and Unsigned integer arrays
---

Unlike their singular counterparts, integer arrays have a type code, a length (number of elements) and the content.

Arrays also encode integers with their full bit-lengths. For instance, in an array, all 16, 32 and 64-bit integers are not shrank based on the most efficient encoding. The tradeoff here is speed vs. size.

#### Array length encoding

After the type code, lengths come next. Length is the number of elements, NOT the number of bytes. This means that the type code determines the number of bytes per element in the array.

Array lengths are encoded in the most efficient way possible. For example, an array with 8 elements can store the length in a single unsigned byte. However, a an array with 300 elements can no longer be stored in a single byte and must use 2 bytes (unsigned short). Using 4 or 8 bytes would be wasteful therefore we stop at using 2 bytes to encode the length. This same technique is used for larger arrays as well.


| Name of Type Code                     | Decimal Value | Hex Value | Bytes of Content Length | Element Size |
|---------------------------------------|---------------|-----------|-------------------------|--------------|
| Signed Byte Array w/ 8-bit Length     |             8 |      0x08 |                       1 |            1 |
| Signed Byte Array w/ 16-bit Length    |             9 |      0x09 |                       2 |            1 |
| Signed Byte Array w/ 32-bit Length    |            10 |      0x0A |                       4 |            1 |
| Signed Byte Array w/ 64-bit Length    |            11 |      0x0B |                       8 |            1 |
|                                       |               |           |                         |              |
| Unsigned Byte Array w/ 8-bit Length   |            13 |      0x0D |                       1 |            1 |
| Unsigned Byte Array w/ 16-bit Length  |            14 |      0x0E |                       2 |            1 |
| Unsigned Byte Array w/ 32-bit Length  |            15 |      0x0F |                       4 |            1 |
| Unsigned Byte Array w/ 64-bit Length  |            16 |      0x10 |                       8 |            1 |
|                                       |               |           |                         |              |
| Signed Short Array w/ 8-bit Length    |            19 |      0x13 |                       1 |            2 |
| Signed Short Array w/ 16-bit Length   |            20 |      0x14 |                       2 |            2 |
| Signed Short Array w/ 32-bit Length   |            21 |      0x15 |                       4 |            2 |
| Signed Short Array w/ 64-bit Length   |            22 |      0x16 |                       8 |            2 |
|                                       |               |           |                         |              |
| Unsigned Short Array w/ 8-bit Length  |            25 |      0x19 |                       1 |            2 |
| Unsigned Short Array w/ 16-bit Length |            26 |      0x1A |                       2 |            2 |
| Unsigned Short Array w/ 32-bit Length |            27 |      0x1B |                       4 |            2 |
| Unsigned Short Array w/ 64-bit Length |            28 |      0x1C |                       8 |            2 |
|                                       |               |           |                         |              |
| Signed Int Array w/ 8-bit Length      |            32 |      0x20 |                       1 |            4 |
| Signed Int Array w/ 16-bit Length     |            33 |      0x21 |                       2 |            4 |
| Signed Int Array w/ 32-bit Length     |            34 |      0x22 |                       4 |            4 |
| Signed Int Array w/ 64-bit Length     |            35 |      0x23 |                       8 |            4 |
|                                       |               |           |                         |              |
| Unsigned Int Array w/ 8-bit Length    |            39 |      0x27 |                       1 |            4 |
| Unsigned Int Array w/ 16-bit Length   |            40 |      0x28 |                       2 |            4 |
| Unsigned Int Array w/ 32-bit Length   |            41 |      0x29 |                       4 |            4 |
| Unsigned Int Array w/ 64-bit Length   |            42 |      0x2A |                       8 |            4 |
|                                       |               |           |                         |              |
| Unsigned Long Array w/ 8-bit Length   |            55 |      0x37 |                       1 |            8 |
| Unsigned Long Array w/ 16-bit Length  |            56 |      0x38 |                       2 |            8 |
| Unsigned Long Array w/ 32-bit Length  |            57 |      0x39 |                       4 |            8 |
| Unsigned Long Array w/ 64-bit Length  |            58 |      0x3A |                       8 |            8 |
|                                       |               |           |                         |              |
| Signed Long Array w/ 8-bit Length     |            47 |      0x2F |                       1 |            8 |
| Signed Long Array w/ 16-bit Length    |            48 |      0x30 |                       2 |            8 |
| Signed Long Array w/ 32-bit Length    |            49 |      0x31 |                       4 |            8 |
| Signed Long Array w/ 64-bit Length    |            50 |      0x32 |                       8 |            8 |


### Floating-point numbers

Floating point numbers are treated very similar to integers. Both double and single precision numbers only have a type code directly followed by the value.

| Name of Type Code | Decimal Value | Hex Value |
|-------------------|---------------|-----------|
| Float             |            64 |      0x40 |
| Double            |            59 |      0x3B |

### Floating-point Arrays

Floating-point arrays consist of a type code, an efficiently encoded length, and the values. Once again the array length is the number of elements in the array, NOT the byte length. The number of bytes used for the value depends on the type code and the number of elements. In arrays, all floats are 32-bit and all doubles are 64-bit.

| Name of Type Code              | Decimal Value | Hex Value | Bytes of Content Length | Element Size |
|--------------------------------|---------------|-----------|-------------------------|--------------|
| Float Array w/ 8-bit length    |            65 |      0x41 |                       1 |            4 |
| Float Array w/ 16-bit length   |            66 |      0x42 |                       2 |            4 |
| Float Array w/ 32-bit length   |            67 |      0x43 |                       4 |            4 |
| Float Array w/ 64-bit length   |            68 |      0x44 |                       8 |            4 |
|                                |               |           |                         |              |
| Double Array w/ 8-bit length   |            60 |      0x3C |                       1 |            8 |
| Double Array w/ 16-bit length  |            61 |      0x3D |                       2 |            8 |
| Double Array w/ 32-bit length  |            62 |      0x3E |                       4 |            8 |
| Double Array w/ 64-bit length  |            63 |      0x3F |                       8 |            8 |


### Strings
---

Strings are unique among the other field types. They are UTF-8 encoded byte arrays. Strings consist of a type code, a length and a byte array. The type code determines the number of bytes which store the length of the string. Strings are encoded in a similar way to the integer and float arrays. The string length is stored using the fewest number of bits allowed (power of 2).

| Name of Type Code        | Decimal Value | Hex Value | Bytes of Content Length |
|--------------------------|---------------|-----------|-------------------------|
| String w/ 8-bit length   |            69 |      0x45 |                       1 |
| String w/ 16-bit length  |            70 |      0x46 |                       2 |
| String w/ 32-bit length  |            71 |      0x47 |                       4 |
| String w/ 64-bit length  |            72 |      0x48 |                       8 |

### String Arrays
---

String arrays are unique among the other array types as the elements can be different lengths. They consist of a type code and a length. The length represents the number of elements in the array. Each element in the array is encoded as a single string would be with a type code, a length and the UTF-8 data. The array has been read completely when the number of elements have been read.

After reading the string array header (type code and length) the next byte should be a string type code if the array length is greater than 0. If the next byte (after the length) is not a string type code, an error should be raised.

| Name of Type Code              | Decimal Value | Hex Value | Bytes of Content Length |
|--------------------------------|---------------|-----------|-------------------------|
| String Array w/ 8-bit length   |            73 |      0x49 |                       1 |
| String Array w/ 16-bit length  |            74 |      0x4A |                       2 |
| String Array w/ 32-bit length  |            75 |      0x4B |                       4 |
| String Array w/ 64-bit length  |            76 |      0x4C |                       8 |

### Timestamps
---

Timestamps are one of the simplest types as they only have a type code and a value. The value is a signed 64-bit integer in nanoseconds UTC.

Timestam arrays are a special integer arary. The binary representation of a timestamp array is nearly identical to a signed 64-bit integer array. The only difference is the type code.

| Name of Type Code                 | Decimal Value | Hex Value | Bytes of Content Length | Element Size |
|-----------------------------------|---------------|-----------|-------------------------|--------------|
| Timestamp                         |            77 |      0x4D |                       0 |            8 |
|                                   |               |           |                         |              |
| Timestamp Array w/ 8-bit length   |            78 |      0x4E |                       1 |            8 |
| Timestamp Array w/ 16-bit length  |            79 |      0x4F |                       2 |            8 |
| Timestamp Array w/ 32-bit length  |            80 |      0x50 |                       4 |            8 |
| Timestamp Array w/ 64-bit length  |            81 |      0x51 |                       8 |            8 |

### Tuples
---

| Name of Type Code        | Decimal Value | Hex Value | Bytes of Content Length |
|--------------------------|---------------|-----------|-------------------------|
| Tuple8Code               |            82 |      0x52 |                       1 |
| Tuple16Code              |            83 |      0x53 |                       2 |
| Tuple32Code              |            84 |      0x54 |                       4 |
| Tuple64Code              |            85 |      0x55 |                       8 |
| TupleArray8Code          |            86 |      0x56 |                       1 |
| TupleArray16Code         |            87 |      0x57 |                       2 |
| TupleArray32Code         |            88 |      0x58 |                       4 |
| TupleArray64Code         |            89 |      0x59 |                       8 |

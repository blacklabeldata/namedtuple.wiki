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

| Name of Type Code        | Decimal Value | Bytes of Content Length |
|--------------------------|---------------|-------------------------|
| True                     |           1   |                      0  |
| False                    |           2   |                      0  |

### Boolean Arrays

Boolean arrays are simply an array of bytes with particular semantics. Each byte is a boolean value and any non zero byte is treated as `true`. All array types have a type code and the number of items in the array.

Depending on the number of elements in the array, the smallest unsigned integer is used to represent the length.

For instance, if there are only 200 elements in the list, a single unsigned byte can represent the full length of the array. If the array is 300 elements long, then the length must be stored in a 16-bit unsigned integer. All array types are encoded similarly.


| Name of Type Code        | Decimal Value | Bytes of Content Length |
|--------------------------|---------------|-------------------------|
| BooleanArray8Code        |           3   |                      1  |
| BooleanArray16Code       |           4   |                      2  |
| BooleanArray32Code       |           5   |                      4  |
| BooleanArray64Code       |           6   |                      8  |

### Signed 8-bit integers
---

| Name of Type Code        | Decimal Value | Bytes of Content Length |
|--------------------------|---------------|-------------------------|
| ByteCode                 |           7   |                      0  |
| ByteArray8Code           |           8   |                      1  |
| ByteArray16Code          |           9   |                      2  |
| ByteArray32Code          |           10  |                      4  |
| ByteArray64Code          |           11  |                      8  |

### Unsigned 8-bit integers
---

| Name of Type Code        | Decimal Value | Bytes of Content Length |
|--------------------------|---------------|-------------------------|
| UnsignedByteCode         |           12  |                      0  |
| UnsignedByteArray8Code   |           13  |                      1  |
| UnsignedByteArray16Code  |           14  |                      2  |
| UnsignedByteArray32Code  |           15  |                      4  |
| UnsignedByteArray64Code  |           16  |                      8  |

### Signed 16-bit integers
---

| Name of Type Code        | Decimal Value | Bytes of Content Length |
|--------------------------|---------------|-------------------------|
| Short8Code               |           17  |                      0  |
| Short16Code              |           18  |                      0  |
| ShortArray8Code          |           19  |                      1  |
| ShortArray16Code         |           20  |                      2  |
| ShortArray32Code         |           21  |                      4  |
| ShortArray64Code         |           22  |                      8  |

### Unsigned 16-bit integers
---

| Name of Type Code        | Decimal Value | Bytes of Content Length |
|--------------------------|---------------|-------------------------|
| UnsignedShort8Code       |           23  |                      0  |
| UnsignedShort16Code      |           24  |                      0  |
| UnsignedShortArray8Code  |           25  |                      1  |
| UnsignedShortArray16Code |           26  |                      2  |
| UnsignedShortArray32Code |           27  |                      4  |
| UnsignedShortArray64Code |           28  |                      8  |

### Signed 32-bit integers
---

| Name of Type Code        | Decimal Value | Bytes of Content Length |
|--------------------------|---------------|-------------------------|
| Int8Code                 |           29  |                      0  |
| Int16Code                |           30  |                      0  |
| Int32Code                |           31  |                      0  |
| IntArray8Code            |           32  |                      1  |
| IntArray16Code           |           33  |                      2  |
| IntArray32Code           |           34  |                      4  |
| IntArray64Code           |           35  |                      8  |

### Unsigned 32-bit integers
---

| Name of Type Code        | Decimal Value | Bytes of Content Length |
|--------------------------|---------------|-------------------------|
| UnsignedInt8Code         |           36  |                      0  |
| UnsignedInt16Code        |           37  |                      0  |
| UnsignedInt32Code        |           38  |                      0  |
| UnsignedIntArray8Code    |           39  |                      1  |
| UnsignedIntArray16Code   |           40  |                      2  |
| UnsignedIntArray32Code   |           41  |                      4  |
| UnsignedIntArray64Code   |           42  |                      8  |

### Signed 64-bit integers
---

| Name of Type Code        | Decimal Value | Bytes of Content Length |
|--------------------------|---------------|-------------------------|
| Long8Code                |           43  |                      0  |
| Long16Code               |           44  |                      0  |
| Long32Code               |           45  |                      0  |
| Long64Code               |           46  |                      0  |
| LongArray8Code           |           47  |                      1  |
| LongArray16Code          |           48  |                      2  |
| LongArray32Code          |           49  |                      4  |
| LongArray64Code          |           50  |                      8  |

### Unsigned 64-bit integers
---

| Name of Type Code        | Decimal Value | Bytes of Content Length |
|--------------------------|---------------|-------------------------|
| UnsignedLong8Code        |           51  |                      0  |
| UnsignedLong16Code       |           52  |                      0  |
| UnsignedLong32Code       |           53  |                      0  |
| UnsignedLong64Code       |           54  |                      0  |
| UnsignedLongArray8Code   |           55  |                      1  |
| UnsignedLongArray16Code  |           56  |                      2  |
| UnsignedLongArray32Code  |           57  |                      4  |
| UnsignedLongArray64Code  |           58  |                      8  |

### 64-bit double-precision floating-point
---

| Name of Type Code        | Decimal Value | Bytes of Content Length |
|--------------------------|---------------|-------------------------|
| DoubleCode               |           59  |                      0  |
| DoubleArray8Code         |           60  |                      1  |
| DoubleArray16Code        |           61  |                      2  |
| DoubleArray32Code        |           62  |                      4  |
| DoubleArray64Code        |           63  |                      8  |

### 32-bit double-precision floating-point
---

| Name of Type Code        | Decimal Value | Bytes of Content Length |
|--------------------------|---------------|-------------------------|
| FloatCode                |           64  |                      0  |
| FloatArray8Code          |           65  |                      1  |
| FloatArray16Code         |           66  |                      2  |
| FloatArray32Code         |           67  |                      4  |
| FloatArray64Code         |           68  |                      8  |

### Strings
---

| Name of Type Code        | Decimal Value | Bytes of Content Length |
|--------------------------|---------------|-------------------------|
| String8Code              |           69  |                      1  |
| String16Code             |           70  |                      2  |
| String32Code             |           71  |                      4  |
| String64Code             |           72  |                      8  |
| StringArray8Code         |           73  |                      1  |
| StringArray16Code        |           74  |                      2  |
| StringArray32Code        |           75  |                      4  |
| StringArray64Code        |           76  |                      8  |

### Timestamps
---

| Name of Type Code        | Decimal Value | Bytes of Content Length |
|--------------------------|---------------|-------------------------|
| TimestampCode            |           77  |                      0  |
| TimestampArray8Code      |           78  |                      1  |
| TimestampArray16Code     |           79  |                      2  |
| TimestampArray32Code     |           80  |                      4  |
| TimestampArray64Code     |           81  |                      8  |

### Tuples
---

| Name of Type Code        | Decimal Value | Bytes of Content Length |
|--------------------------|---------------|-------------------------|
| Tuple8Code               |           82  |                      1  |
| Tuple16Code              |           83  |                      2  |
| Tuple32Code              |           84  |                      4  |
| Tuple64Code              |           85  |                      8  |
| TupleArray8Code          |           86  |                      1  |
| TupleArray16Code         |           87  |                      2  |
| TupleArray32Code         |           88  |                      4  |
| TupleArray64Code         |           89  |                      8  |
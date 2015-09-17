There are 3 concepts: 
* Protocol header
* Tuple Header
* Tuple data consisting of data fields


## Protocol Header

The protocol header preceeds everything in one message. It has a size enum and a version
in the first byte. The size enum determines the length of the packet.

#### Byte Layout

```
size enum           2 bits
protocol version    6 bits
data length         {depends on size enum}
    if size enum is 0
        data length is 1 byte
    if size enum is 1
        data length is 2 bytes
    if size enum is 2
        data length is 4 bytes
    if size enum is 3
        data length is 8 bytes
    data length should include both the tuple header and the payload
```

## Tuple Header - Version 1

The tuple header describes the version, the namespace and type, the 
number of fields and field offset size. After the field count, the 
field offsets are listed. The offset size depends on the size enum.

#### Byte Layout

```
size enum           2 bits
tuple version       6 bits
namespace hash      (+4) - {uint32}
hash code           (+4) - {uint32}
field count         (+4) - {uint32}
field offsets       {depends on size enum and field count}
    if size enum is 0
        data offset is 1 byte
    if size enum is 1
        data offset is 2 bytes
    if size enum is 2
        data offset is 4 bytes
    if size enum is 3
        data offset is 8 bytes
```

## Tuple Fields

Each field has a type code (uint8), an optional length (some fields don't need it), and the data.

More detailed docs on each field can be found [here](https://github.com/blacklabeldata/namedtuple/wiki/Data-Types).

# Example Encoding

## Schema

```
package example

type Location {
    version 1 {
        required float32 lon
        required float32 lat
        optional float32 alt
    }
}

type Message {
    version 1 {
        required string userid
        required string payload
        optional Location loc
    }
}
```

## Example

```JSON
{
    "userid": "eliquious",
    "payload": "Vacation in Miami, FL"
    "loc": {
        "lon": -80.4020462,
        "lat": 25.9942455,
        "alt": -33
    }
}
```

## Binary Representation (83 bytes)

```
size enum           2 bits              - 00
protocol version    6 bits              - 1
data length         (+1) - {uint8}      - 83

size enum           2 bits              - 00
tuple version       6 bits              - version 1
namespace hash      (+4) - {uint32}     - fvh32 of 'example'
hash code           (+4) - {uint32}     - fvh32 of 'Message'
field count         (+4) - {uint32}     - 3

field 1: userid     (+1) - {uint8}      - offset of userid
field 2: userid     (+1) - {uint8}      - offset of payload
field 3: loc        (+1) - {uint8}      - offset of location

userid type code    (+1) - {uint8}      - string8 type code
userid length       (+1) - {uint8}      - length of string
userid string       (+9) - {[]byte}     - "eliquious"

payload type code   (+1) - {uint8}      - string8 type code
payload length      (+1) - {uint8}      - length of string
payload string      (+21) - {[]byte}    - "Vacation in Miami, FL"

(+33) - Location tuple
size enum           2 bits
protocol version    6 bits
data length         (+1) - {uint8}      - payload is 31 bytes

size enum           2 bits              - 00
tuple version       6 bits              - version 1
namespace hash      (+4) - {uint32}     - fvh32 of 'example'
hash code           (+4) - {uint32}     - fvh32 of 'Location'
field count         (+4) - {uint32}     - 3

field 1: lon        (+1) - {uint8}      - offset of lon
field 2: lat        (+1) - {uint8}      - offset of lat
field 3: alt        (+1) - {uint8}      - offset of alt

lon type code       (+1) - {uint8}      - float32 type code
lon float32         (+4) - {float32}    - float32

lat type code       (+1) - {uint8}      - float32 type code
lat float32         (+4) - {float32}    - float32

alt type code       (+1) - {uint8}      - float32 type code
alt float32         (+4) - {float32}    - float32
```

## JSON Representation (109 bytes)

```
{"userid":"eliquious","payload":"Vacation in Miami, FL","loc":{"lon":-80.4020462,"lat":25.9942455,"alt":-33}}
```
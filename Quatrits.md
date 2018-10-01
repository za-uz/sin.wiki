Quatrits are a compressed/serialized form of Trits. One Quatrits has a size of one byte (= eight bits), and contains 4 Trits. This means, every Trit is stored in two bits therefore having a value range of [-2,1].

# `-2`
Since we don't really need -2 when storing Trits, it can be used as some kind of "special value". Currently, it is used to signify, that a list of Quatrits is over e.g. `[-1,0,1,0],[-1,-2,-2,-2]`

# IRI approach

To compress Trits, the IRI converts every 5 Trits (= 243 different values) to one byte (= 256 different values). The advantage of this approach is, that it stores 5 Trits per byte instead of only 4. The advantage of the Quatrit approach is, that it's faster to convert. Because there is no arithmetic

## iri_recv and iri_send components
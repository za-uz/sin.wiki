Quatrits are a compressed/serialized form of Trits. One Quatrits has a size of one byte (= eight bits), and contains 4 Trits. This means, every Trit is stored in two bits therefore having a value range of [-2,1].

# `-2`
Since we don't really need -2 when storing Trits, it can be used as some kind of "special value". Currently, it is used to signify, that a list of Quatrits is over e.g. `[-1,0,1,0],[-1,-2,-2,-2]`

#
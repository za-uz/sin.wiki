Quatrits are a compressed/serialized form of Trits. One Quatrit has a size of one byte (= eight bits) and contains 4 Trits. This means every Trit is stored in two bits, therefore, having a value range of [-2,1].

```
00 =  0
01 =  1
10 = -2
11 = -1
```

```
2 bytes = 2 Quatrits; e.g. 1100 0100 1110 1010 = -1,0,1,0,-1,-2,-2,-2
```

# `-2`
Since we don't really need -2 when storing Trits, it can be used as some kind of "special value". Currently, it is used to signify, that a list of Quatrits is over e.g. `[-1,0,1,0],[-1,-2,-2,-2]`

# IRI approach

To compress Trits, the IRI converts every 5 Trits (= 243 different values) to one byte (= 256 different values). The advantage of this approach is, that it stores 5 Trits per byte instead of only 4. The advantage of the Quatrit approach is, that it's faster to convert because you only have to use `>>` and `&` operators to convert from Quatrits to Trits.

## iri_recv and iri_send components

Ultimately, SIN-Nodes should be able to be neighbored with IRI-Nodes and vice versa. This can be easily implemented by just sticking an `iri_recv` component before `recv` and an `iri_send` component after `send`. These convert the "IRI compressed trits" to Quatrits and vice versa.

# C Implementation

In C we can use "[bit fields][1]" in structs to implement Quatrits like this:

```C
struct Quatrit
{
        signed char t1:2;
        signed char t2:2;
        signed char t3:2;
        signed char t4:2;
};

typedef signed char Trit;

Trit
Quatrit_get(struct Quatrit *trits, size_t index)
{
	switch (index % 4) {
	case 0:
		return trits[index / 4].t1;
	case 1:
		return trits[index / 4].t2;
	case 2:
		return trits[index / 4].t3;
	case 3:
		return trits[index / 4].t4;
	}
	return -2;
}

void
Quatrit_put(struct Quatrit *trits, size_t index, Trit trit)
{
	switch (index % 4) {
	case 0:
		trits[index / 4].t1 = trit;
	case 1:
		trits[index / 4].t2 = trit;
	case 2:
		trits[index / 4].t3 = trit;
	case 3:
		trits[index / 4].t4 = trit;
	}
}
```

[1]: https://www.tutorialspoint.com/cprogramming/c_bit_fields.htm



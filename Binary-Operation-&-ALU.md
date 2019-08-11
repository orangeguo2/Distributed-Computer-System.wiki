Explore how the arithmetic and logical operations on bits of a word are actually implemented by the ALU.

Implement a 32-bit word as an array of 4 unsigned bytes, and access individual bits. The memory is configured for big-endian order.


```c
/** Get lowest bit value */
#define toBit(v) ((v)&1)

/** Negate bit value */
#define notBit(v) (1-toBit(v))

/** definition of a word as a sequence of wordbytes bytes */
typedef byte word[4];  // wordbytes

bit getBitOfWord(const word op, unsigned bitofword) {
	unsigned byteno = bitofword >> 3;  // divide by 8
	if (wordendian == bigendian) {
		byteno = (wordbytes-1) - byteno;
	}
	unsigned bitofbyte = bitofword & 0x7;  // mod 8
	return (op[byteno] >> bitofbyte) & 1; // extract bit
}
```


This part includes arithmetic operations (add, sub, mul, div, negative) logical operations (and, or, xor, not, mask), shift operations (logical, circular, arithmetic), and conditional tests (eq, ge, lt). They operate on the bits of their word parameters, and return a result word. The ALU operations use 2's complement arithmetic.

Here are two examples of ALU operations. 
1. Arithmetic shift word by count. Same as multiplying or dividing by power of 2. Fills in with 0 from the right, and the sign bit from the left.
2. Product of two word operands.


```c

void ashWord(word result, const word op, int count) {
	int c = abs(count);
	if (c >= wordsize) {
		c = wordsize - 1;
	}

	// local copy in case op and result overlap
	word localop;
	setWord(localop, op);

	uint8_t sign = getBitOfWord(localop, wordtopbit);
	if (count < 0) {
		// move upper bits of word right
		for (int b = wordtopbit - 1; b >= c; b--) {
			bit t = getBitOfWord(localop, b);
			setBitOfWord(result, b - c, t);
		}
		// clear upper bits of word to sign bit
		for (int b = c; b >= 1; b--) {
			setBitOfWord(result, wordtopbit - b, sign);
		}
	} else {
		// move lower bits of word left
		for (int b = wordtopbit - 1; b >= c; b--) {
			bit t = getBitOfWord(localop, b - c);
			setBitOfWord(result, b, t);
		}
		// clear lower bits of word
		for (int b = c - 1; b >= 0; b--) {
			setBitOfWord(result, b, 0);
		}
	}
	// set top bit of word
	setBitOfWord(result, wordtopbit, sign);
}
```
```c
void mulWord(word result, const word op1, const word op2) {

	word local1, local2;
	setWord(local1, op1);
	setWord(local2, op2);

	setWord(result, zeroWord);

	bit sign1 = getBitOfWord(op1, wordtopbit);
	bit sign2 = getBitOfWord(op2, wordtopbit);
	bit sign = sign1 ^ sign2;

	if (testLtWord(local1)) {
		negativeWord(local1, op1);
	}
	if (testLtWord(local2)) {
		negativeWord(local2, op2);
	}

	for (uint8_t b = 0; b <= wordtopbit - 1; b++) {
		if (getBitOfWord(local2, b)) {
			word resultTemp;
			addWord(resultTemp, result, local1);
			setWord(result, resultTemp);
		}
		//lshWord(word result, const word op, int count);
		lshWord(local1, local1, 1);
	}
	setBitOfWord(result, wordtopbit, sign);
}

```
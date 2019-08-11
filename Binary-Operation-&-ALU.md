Explore how the arithmetic and logical operations on bits of a word are actually implemented by the ALU.

Implement a word as an array of unsigned bytes, and provide functions for accessing individual bits.



'''c 
bit getBitOfWord(const word op, unsigned bitofword) {
	unsigned byteno = bitofword >> 3;  // divide by 8
	if (wordendian == bigendian) {
		byteno = (wordbytes-1) - byteno;
	}
	unsigned bitofbyte = bitofword & 0x7;  // mod 8
	return (op[byteno] >> bitofbyte) & 1; // extract bit
}
'''
The definitions are for a 32-bit word with 4 bytes, but the values could be adjusted to support any number of bytes per word.

The memory is configured for big-endian order. 


word functions performed by the ALU

These include arithmetic operations (add, sub, mul, div, negative) logical operations (and, or, xor, not, mask), shift operations (logical, circular, arithmetic), and conditional tests (eq, ge, lt). They operate on the bits of their word parameters, and return a result word. The ALU operations use 2's complement arithmetic.
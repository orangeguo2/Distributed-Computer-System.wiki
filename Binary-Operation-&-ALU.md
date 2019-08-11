Explore how the arithmetic and logical operations on bits of a word are actually implemented by the ALU.

Implement a word as an array of unsigned bytes, and provide functions for accessing individual bits.



![1565505861084](https://user-images.githubusercontent.com/36240651/62830784-588d8100-bbc9-11e9-8b49-a1492b9f7af8.jpg)
The definitions are for a 32-bit word with 4 bytes, but the values could be adjusted to support any number of bytes per word.

The memory is configured for big-endian order. 


word functions performed by the ALU

These include arithmetic operations (add, sub, mul, div, negative) logical operations (and, or, xor, not, mask), shift operations (logical, circular, arithmetic), and conditional tests (eq, ge, lt). They operate on the bits of their word parameters, and return a result word. The ALU operations use 2's complement arithmetic.

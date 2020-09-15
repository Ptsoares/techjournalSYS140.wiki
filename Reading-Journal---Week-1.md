## Number Systems - Decimal, Binary, Octal, and Hexadecimal
- Binary/Base Two = Two digits to form any number
- Octal = Eight digits
- Decimal = Ten digits
- Hexadecimal = Sixteen (10 digits, 6 characters)

- The way we read numbers is based on their place value, and this logic can be taken from the decimal system and utilized in other number systems, such as binary.

* Construction of a number system: (Applies to all)
Ex. Binary
0 -> 1 -> 10 -> 11 -> 100 -> 101 -> 111 -> 1000 -> 1001 -> 1011 -> 1111, etc.
- After exhausting all digits in placeholders, make them zero and add "1" to the left of them, and "refill" the zeroes.

While reading the article, I gradually began to grasp the concept of how binary works, which was initially very confusing. The description was helpful in both visualizing and breaking down the concept. By "re-learning" how the decimal system works, I was able to more clearly view the logic behind binary.

# Hexadecimal Notation:
- Uses 0-9 and A-F (16 values)
Ex. 0,1,2,3,4,5,6,7,8,9,A,B,C,D,E,F
- Letters are not case sensitive.
- Java and C utilize prefix of 0x (or 0X) to signify hexadecimal numbers.

# Number System Conversion:
- By breaking down the number into single units and converting each individual value, you are able to move from one number system to another. For example: 
0x39A7F8 -> Binary:
Break apart the values; 3,9,A,7,F,8.
3=0011, 9=1001, A=1010, 7=0111, F=1111, 8=1000.
This is combined, and you are left with:
001110011010011111111000, or 39,107,158 in decimal notation.
- The opposite can be achieved by breaking the binary into chunks, specifically four digit long pieces (supplement with zeroes on the end if binary is not evenly divided by four).

Like with binary, hexadecimal notation simply required undoing your knowledge of the decimal system in order to comprehend the similar fundamental values attributed to hexadecimal. In doing so, I was able to clarify notation and learn the basics of conversion.

# Signed and Unsigned Numbers:
- Word: "Unit of data with a defined bit length that a CPU can process..."
- Binary can be represented as a bit word.
- Bits decrease in significance from left to right.
Unsigned Coding:
- The number of bits affects the range that can be represented. For instance;
If z=number of bits, the realm of possible values is:
0 -> 2^z-1

# Two's Compliment Encoding (Signed Numbers):
- The rightmost bit is signed negatively.
- Negative numbers use "1" in the "Sign bit", also known as the most significant bit.
- A positive value conversely has a sign bit of "0".

# Zero Extension:
- Unsigned numbers that need a greater value than their constraints is resolved by placing additional zeroes on the left side of the bit. This is how to expand from 32 bit to 64 bit.

# Sign Extension:
- Signed numbers that need a greater value than their constraints is resolved by extending the sign.
- By swapping all zeroes with ones and vice versa, and adding "1" to the outcome, all that is left to reproduce the sign bit the desired number of times on the left.

The concept of signed and unsigned numbers remains confusing to me, especially because I still do not understand how putting one in as the sign bit makes a number negative. More context would be helpful.

# Binary Numbers and Base Systems as Fast as Possible (Video):
- Binary instructs a computer to turn on or off electricity.
- "Positional Notation" allows numbers to be reused.
- Base two, or binary, makes each place value two times larger than its proceeding value. An example:
In descending order, the number 10011011 has values confirming or denying the existence of the following values in respective fashion; 
x128, x64, x32, x16, x8, x4, x2,x1. This = 155 = (1*2^0)+(1*2^1)+(1*2^3)+(1*2^4)+(1*2^7)

- "Alphanumeric" is using letters as placeholders for numbers.

This video further solidified my understanding of binary and the practical usage of hexadecimal as a base system. What was especially helpful to me was being able to further visualize the base two system, and relate it to an algebraic expression.
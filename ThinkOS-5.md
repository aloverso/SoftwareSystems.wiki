## ThinkOS Chapter 5

**1. Suppose you have the value 128 stored as an unsigned 8-bit number.  What happens if you convert it to a 16-bit number and accidentally apply sign extension?**

When you apply sign extension to an unsigned number, we assume that the number is signed, and in this case add 1’s to the significant bits (since 128 is 100000000). The result is the 16-bit number 1111111110000000, which we can represent in two’s complement by flipping the bits and adding 1. We thus get 0000000001000000 = -128. So accidentally applying sign extension flips the sign of the original number.

**2. Write a C expression that computes the two's complement of 12 using the XOR bitwise operator.  Try it out and confirm that the result is interpreted as -12.**

```int x = 12 ^ -8;```

**3. Can you guess why IEEE floating-point uses biased integers to represent the exponent rather than a sign bit or two's complement?**

Biased integers allow us to divide the bits we have in half, so we can represent negative numbers by shifting what binary number represents 0.  By storing a 0 exponent with the bias at 127, then everything up to 127 can be considered a negative. [source](https://en.wikipedia.org/wiki/Signed_number_representations)

**4. Following the example in Section 5.4, write the 32-bit binary representation of -13 in single precision IEEE floating-point.  What would you get if you accidentally interpreted this value as an integer?**

```
sign bit = 1
exponent = 130 = b10000011
coef = b10100000000000000000000
-13 = b1 10000011 10100000000000000000000
as an integer: 3251634176
```

**5. Write a function that takes a string and converts from lower-case to upper-case by flipping the sixth bit.  As a challenge, you can make a faster version by reading the string 32 or 64 bits at a time, rather than one character at a time.  This optimization is made easier if the length of the string is a multiple of 4 or 8 bytes.**

[link to code](https://github.com/aloverso/SoftwareSystems/blob/master/ThinkOS%2Flowerupperanne.c)
```
void lower_to_upper(char in[])
{
  int i;
  for (i = 0; i < strlen(in); i++)
  {
    printf("%c\n", in[i] ^ ' ');
  }
}
```
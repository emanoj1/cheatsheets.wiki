## Main Bases

### Decimal = Base 10
Contains 10 numbers: 0,1,2,3,4,5,6,7,8,9\
Represented as X<sub>10</sub> (E.g: 456<sub>10</sub>)

### Hexadecimal = Base 16
Contains 16 numbers: 0,1,2,3,4,5,6,7,8,9,A,B,C,D,E,F\
Represented as X<sub>16</sub> (E.g: E3<sub>16</sub>)

### Binary = Base 2
Contains 2 numbers: 0,1\
Represented as X<sub>2</sub>\
E.g: 1010<SUB>2</sub>

## Other Bases
You can also have other bases like Base 5, Base 12, Base 17, etc.

## Conversion Methods
### Decimal to Binary
Step 1 - Divide the decimal number by 2 (binary) and collect the quotient and remainder.\
Step 2 - Divide each quotient by 2 till it's not divisible anymore.\
Example - 143<sub>10</sub>

![Decimal to Binary](https://github.com/emanoj1/cheatsheets/blob/main/images/143-dec-to-bin.png)\
Step 3 - Starting with the last quotient (in blue), go up the remainder column and collect all the 0 and 1 sequentially.\
Answer: 10001111<sub>2</sub>

### Binary to Decimal
Step 1 - Multiple each number in the binary by the power of 2 based on their places.\
Step 2 - Add all the numbers together.

Example: 101110<sub>2</sub>

1x2<sup>5</sup> + 0x2<sup>4</sup> + 1x2<sup>3</sup> + 1x2<sup>2</sup> + 1x2<sup>1</sup> + 0x2<sup>0</sup>\
1x32 + 0x16 + 1x8 + 1x4 + 1x2 + 0x1\
32 + 0 + 8 + 4 + 2 + 0\
= 46<sub>10</sub>

### Hexadecimal to Decimal
Step 1 - Multiply each Hexadecimal number by the power of 16 and its places.\
Step 2 - Add the numbers.\
Examples below:

![Hexadecimal to Decimal conversion](https://github.com/emanoj1/cheatsheets/blob/main/images/hexd-to-dec.png)

### Hexadecimal to Binary
Step 1 - Convert to Decimal first (_multiply by the power of 16 and add_)\
Step 2 - Convert Decimal to Binary (_divide the decimal number by 2, collect the final quotient and all remainders_)\

Example below: Converting A6F<sub>16</sub> to a binary

![Hexadecimal to Binary conversion](https://github.com/emanoj1/cheatsheets/blob/main/images/hexd-to-bin.png)

### Binary to Hexadecimal

Step 1 - Use the Grouping table.

![Hexadecimal and Binary table](https://github.com/emanoj1/cheatsheets/blob/main/images/hexad-to-binary-table.png)

Step 2 - Split the binary number into a set of 4, right to left.\
Step 3 - Match the Binary number to its corresponding Hexadecimal equivalent.

Examples:
1) Binary number: 110001011111<sub>2</sub>
> Split to 4: 1100 0101 1111\
> Match each set on the table (1100 is C, 0101 is 5, 1111 is F)\
> ANSWER = C5F<sub>16</sub> 

2) Binary number: 1111101010<sub>2</sub>
> Split to 4: 11 1110 1010\
> For numbers that are less than 4 in the split, add two zeros in the front. So, 11 is 0011.\
> Final split: 0011 1110 1010\
> Match on the table
> ANSWER = 3EA<sub>16</sub> 

### Hexadecimal Color to RGB Color

Step 1: Split the 6 Hexadecimal color values into pairs.\
Step 2: Convert each pair to its decimal value.\
Step 3: Bring each of the 3 values and present them as the RGB value.

Example: Convert #0122FF to its RGB value.

![Hexa color to RGB](https://github.com/emanoj1/cheatsheets/blob/main/images/hexad-to-rgb.png)


***

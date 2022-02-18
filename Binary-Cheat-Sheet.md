1. Bit = binary digit (either a 0, meaning non-transmitting, or a 1, meaning transmitting) 
2. 8 bits in a byte
3. ASCII is a set of rules that converts bytes into letters -- so that computers can read language. It was developed in 1960-ish. Each letter has a byte that corresponds to it.
4. To convert a byte to a letter, you need to first convert it into a number, and then (using the table below), find the letter that corresponds to that number. 
5. The first three bits of your ASCII byte can be ignored. 
6. The remaining five bits tell us whether or not we add the following numbers: 16, 8, 4, 2, 1 (these numbers are 2^n, but you can just memorize them). Each position corresponds to one number. 


EXAMPLE: 


01101100 (8 + 4 = 12) (12 corresponds to L) <br>
01101111 (8 + 4 + 2 + 1 = 15) (15 corresponds to O) <br>
01110110 (16 + 4 + 2 = 22) (22 corresponds to V) <br>
01100101 <br>
01101100 <br>
01100001  <br>
01100011 <br>
01100101<br>
This spells "lovelace" (as in Ada). 

space: 00100000

1	A<br>
2	B<br>
3	C<br>
4	D<br>
5	E<br>
6	F<br>
7	G<br>
8	H<br>
9	I<br>
10	J<br>
11	K<br>
12	L<br>
13	M<br>
14	N<br>
15	O<br>
16	P<br>
17	Q<br>
18	R<br>
19	S<br>
20	T<br>
21	U<br>
22	V<br>
23	W<br>
24	X<br>
25	Y<br>
26	Z<br>

READING PRACTICE

01000010 
01101100 
01100001 
01101110 
01101011 

01101111 
01110101 
01110100 

01001101
01001111
01001001
01010011
01010100

01010100
01001111
01000001
01000100

01100010
01100001
01101100
01110100
01101000
01100001
01111010
01100001
01110010

01100111
01100101
01101101

01000010
00000001
01001100
01001100
01000101
01010100


WRITING

When writing, FIRST BECOMES LAST. 





[key to the practice: blank, out, moist, toad, BALTHAZAR, gem, ballet]
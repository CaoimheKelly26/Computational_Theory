# Computational_Theory

This repository contains my work for the Computational Theory module assessment (Winter 2026/27).

The assessment is based on the Secure Hash Standard (SHA-256) and involves investigating, developing and implementing the SHA-256 cryptographic hash algorithm in Python.

This Repository contain six problems, covering the Representation of SHA-256 data, bitwise operations, generation of constants, message padding and parsing, the compression function, and the complete SHA-256 implementation.

Each problem is documented in the Jupyter notebook, problems.ipynb, using Markdown explanations, Python code examples, testing and relevant references.

Status: Work in progress (TBC)

## Problems 
### Problem 1 - Representing SHA-256 Data
Status: Completed

This problem involved investigating how the different types of data used in SHA-256 can be represented in Python before implementing the algorithm.

I explored the use of Python integers to represent 32-bit words, using bitwise masks to ensure values remain within the required 32-bit range. Lists were used to store sequences of 32-bit words, while string were converted into bytes using UTF-8 encoding to represent input messages.

I also investigated how to represent 512-bit message blocks and 256-bit hash values using Python's bytes data type. Finally, I explored big-endian integer representation using Python's int.from_bytes() method.

Small Python code examples were included throughout to demonstrate each representation and explain why the chosen data types are appropriate for SHA-256.

### Problem 2 - SHA-256 Bitwise Operations
Status: Completed

This problem involved implementing the six Boolean and bitwise functions used within the SHA-256 algorithm. NumPy was used to represent values as 32-bit unsigned integers (np.uint32), ensuring that the operations follow the required 32-bir format.

I first implemented the Ch(x, y, z) function, which selects bits from either y or z depending on the corresponding bits in x. Then I implemented the Maj(x, y, z) function, which determines the majority bit value across three inputs.

Next, I implemented...
- Sigma0(x) -> combines right rotations of 2, 13 and 22 bits using XOR.
- Sigma1(x) -> combines right rotations of 6, 11 and 25 bits using XOR.

These functions are used during SHA-256 compression process to mis and transform the working variables.

Finally, I implemented...
- sigma0(x) -> combines right rotations of 7 and 18 bits with a logical right shift of 3 bits.
- sigma1(x) -> combines right rotations of 17 and 19 bits with a logical right shift of 10 bits.

Each functions includes a docstring or explanatory comments, alongside a Markdown explanation describing its purpose and operation. Testing was carried out using different inputs, including all-zero values, all-one values and mixed bit patterns. Assertions were used to compared the outputs against the expected hexadecimal values and verify that the functions behaved as intended.

### Problem 3 - Generating SHA-256 Round Constants
Status: Completed

This problem involved generating 64 round constants used in the SHA-256 algorithm. These constants are derived from the fractional parts of the cube roots of the first 64 prime numbers, as defined in the Secure Hash Standard.

I first implemented the primes(n) function to generate the first n prime numbers. This functions checks each number to determine whether it is prime and stores the result in a list. Then, I used the function to generate the first 64 prime numbers required for SHA-256.

Next, I used NumPy's np.cbrt() function to calculate the cube roots of those 64 prime numbers. The resulting values were used to extract their fractional parts and convert them into 32-bit unsigned integers.

Finally, I displayed the generated constants in hexadecimal form and compared them against the official SHA-256 round constants provided in the Secure Hash Standard to verify their accuracy.

### Problem 4 - Padding and Parsing Messages
Status: Completed

This problem involved implementing the block_parse(msg) generator function in order to prepare messages for processing by the SHA-256 algorithm. The function accepts a message as a bytes object and applies the padding specified in the Secure Hash Standard.

I started by implementing the padding process by appending a 1 bit to the end of the original message, followed by the required number of zero bits. The padding ensures that the message length reaches 448 bits modulo 512, leaving the final 64 bits available to store the original message length.

Next, I calculated the original message length in bits and converted it into a 64-bit big-endian integer. This value was then appended to the padded message. The implementation also accounts for messages that require either one or two final 512-bit blocks, depending on their length.

Finally, I implemented the initial parsing step by converting groups of four bytes from the padded message into 32-bit integers using the required big-endian byte order. I texted this using a simple message (b"A") and displayed the resulting word in hexadecimal form to verify that the conversion was working correctly.

### Problem 5 - SHA-256 Compression Function
Status: Completed

This problem involved implementing the SHA-256 compression function to process the 512-bit message blocks produced by the block_parse(msg) generator function. The compression function takes each message block and updates the current SHA-256 hash state through a series of 64 rounds.

First, I implemented the message schedule which expands the sixteen 32-bit words from each message block into a schedule of 64 words. I did this by using the two sigma functions, along with the required additions modulo.

Next, I initialised the eight working variables (a through h) using the eight initial SHA-256 hash values. During each of the 64 rounds, I used the Ch and Maj functions, along with the two Sigma functions, in order to calculate the two temporary values, T1 and T2. The corresponding round constant and message schedule word were also incorporated into the calculations.

The eight working variables were updated during each round, with all additions performed to ensure that the values remained within the 32-bit range. After all 64 rounds were completed, the final working variables were added to the previous hash state to produce the updated hash state. This process was repeated for each message block generated by block_parse(msg).

Finally, the implementation was tested using both a single-block message (b"abc") and a two-block message (b"A" * 56). I compared the resulting hashes with Python's built-in hashlib SHA-256 implementation to verify that the compression function was producing the correct results.

### Problem 6 - Complete SHA-256 Implementation
Status: Completed

This problem involves combining the functions developed in the previous problems to create a complete SHA-256 implementation. I created a reusable function called sha256(msg), which accepts a message as a bytes object and returns its SHA-256 digest as a 64-character lowercase hexadecimal string.

The function checks that the input is a bytes object. It then initialises the eight SHA-256 has values and processes each message block generated by the block_parse(msg) function.

For each message block, the function creates a 64-word message schedule and performs the 64 compression rounds using the functions developed in the previous problems. After each block has been processed, the updated working variables are combined with the previous hash state. Once all the blocks have been processed, the final hash values are converted into a hexadecimal string and returned as the SHA-256 digest.

Finally, I tested my implementation against Python's built in hashlib.sha256 function to check that the results matched. I tested a range of different inputs, including an empty message, a short ASCII string, a message containing non-ASCII characters, messages with lengths close to the SHA-256 padding boundaries, and a longer message.

All tests produced matching results when compared with Python's hashlib.sha256 implementation. This confirmed that my SHA-256 implementation was working correctly across different message types and lengths.

## Requirements

This project uses Python and Jupyter Notebook, alongside NumPy for 32-bit unsigned integer operations.
The required Python packages are listed in requirements.txt.

## Getting Started

-1. Clone the repository
- git clone <git@github.com:CaoimheKelly26/Computational_Theory.git>
- cd <Computational_Theory>
- 2.Install the required dependencies
- pip install -r requirements.txt
- Launch the Jupyter Notebook
- jupyter notebook problems.ipynb

## References

The following sources were consulted during Problem 1 to help understand the representation of SHA-256 data and its underlying concepts.

- https://www.tutorialspoint.com/cryptography/sha_512_algorithm.htm -> researching 512-bit message blocks.
- https://www.ssldragon.com/blog/sha-256-algorithm/ -> understanding final 256-bit hash value
- https://www.geeksforgeeks.org/dsa/little-and-big-endian-mystery/ -> understanding big-endian byte ordering

The following sources were consulted during Problem 2 to help understand bitwise operations.

- https://deepwiki.com/in3rsha/sha256-animation/3.3-choice-and-majority-functions#choice-and-majority-functions -> researching choice and majority functions

- https://deepwiki.com/in3rsha/sha256-animation/3.3-choice-and-majority-functions#purpose-of-the-choice-and-majority-functions -> researching choice and majority functions

- https://deepwiki.com/in3rsha/sha256-animation/3.3-choice-and-majority-functions#the-choice-function-ch -> researching choice function

- https://deepwiki.com/in3rsha/sha256-animation/3.3-choice-and-majority-functions#the-majority-function-maj -> researching majority function

- https://deepwiki.com/in3rsha/sha256-animation/3.2-sigma-functions#uppercase-sigma-functions-0-1 -> researching and understanding Sigma0(x)

- https://deepwiki.com/in3rsha/sha256-animation/3.2-sigma-functions#1-usigma1-function -> researching and understand Sigma1(x)

- https://deepwiki.com/in3rsha/sha256-animation/3.2-sigma-functions#lowercase-sigma-functions-0-1 -> researching lowercase sigma 0-1 functions

- https://deepwiki.com/in3rsha/sha256-animation/3.2-sigma-functions#0-sigma0-function -> researching sigma0(x) functins

- https://deepwiki.com/in3rsha/sha256-animation/3.2-sigma-functions#1-sigma1-function -> researching sigma1(x) function

- The following sources were consulted during Problem 3 to help understand bitwise operations.

- https://en.wikipedia.org/wiki/SHA-2 -> Researching and understanding SHA-256

- https://www.ssldragon.com/blog/sha-256-algorithm/ -> Researching and understanding SHA-256

- https://deepwiki.com/in3rsha/sha256-animation/4.1-sha-256-constants#what-are-sha-256-constants -> Understanding prime constants

- https://www.cuemath.com/algebra/cubes-and-cube-roots/ -> understanding cube roots

- https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf?utm_source=chatgpt.com -> SHA-256 constants

- https://nvlpubs.nist.gov/nistpubs/fips/nist.fips.180-4.pdf -> Secure Hash Standard

- The following sources were consulted during Problem 4 to help understand padding and parsing messages

- https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf

- https://www.tutorialspoint.com/cryptography/sha_256_algorithm.htm

- The following sources were consulted during Problem 5 to help understand each step of the compression process

- https://deepwiki.com/secworks/sha256/3.2-message-schedule-implementation#overview-of-the-message-schedule-in-sha-256 -> message schedule construction

- https://azutils.com/blog/how-sha256-works -> purpose of eight working variables

- https://deepwiki.com/in3rsha/sha256-animation/4-constants-and-initial-values#initial-hash-values -> purpose of eight working varibales

- https://crypto.stackexchange.com/questions/5358/what-does-maj-and-ch-mean-in-sha-256-algorithm -> using Ch and Maj functions

- https://deepwiki.com/in3rsha/sha256-animation/3.2-sigma-functions#security-significance -> using the sigma functions

- https://shipthatcode.com/courses/build-sha256/lessons/constants -> round constants incorporation

- https://azutils.com/blog/how-sha256-works -> updating working variables

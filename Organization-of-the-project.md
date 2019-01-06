The `main()` in the end of `main.c` is of course where the execution starts. Most of the perceptron-related code is there. The functions with _read_ in the name actually read something from a file.

`perceptron.h` contains the declaration of the data structure where the data of the perceptron is stored.
The only one instance of `s_perceptron` is declared in the beginning of `main.c`, just after `#include`s.

`perconst.h` contains the maximum dimension constants `#define`d. Yes, some things are dimensioned to a certain maximum, for code simplicitty and because after all they're very small to run on a PC with gigabytes of RAM.

'nullptr.h' defines NULLPTR because I was too lazy to look up where it could be found.

`akmatrix.c` and `akmatrix.h` implement an easy way to handle 2-dimensional `**double**` matrices, hiding _some_ of the tediousness of handling matrices in C. It is based on an old university C book example, but it was revised to be compilable with a modern C compiler. (I used gcc 5.4.0 on Linux.) There are quite a few additions to the example. Perhaps, I'll spin this off to a separate project. `akmatrixtest.c` is just something to test some of the akmatrix bundle apart.

`configuration.txt` is a file that is read to configure the perceptron. The coefficients are supposed to come to some implementation that has learned them, or as well, random, as this is still an example of programming. The format of the file is following: 

There are space separated numbers on lines, no keywords, just numbers and spaces.

Lines:
1. Number of layers - used to dimension actual number of layers in the Perceptron
2. Number of inputs - how many `**double**`s are expected to be read in the input file.

Then there are sets of 3 lines, for each layer, that describe the layer
3.1 Number of neurons
3.2 Weight matrix of the layer in one line; if p = (Number of inputs, or, number of outputs of previous layer, whichever relevant), and q = Number of neurons, the matrix is a p x q matrix of double floating point numbers. The first p numbers make the first line, the next p numbers the second line, the next p numbers third line... etc. 
3.3 The _bias_ or _umbral_ vector. In the _Spanish_ texts about Perceptrons, the _umbral_ value is substracted from the weighted sum of inputs before applying the (sigmoid) activation function. The format of the vector in the configuration.txt file is that on one line, there are the _umbral_ values for each neuron on the layer; _umbral_ for neuron 0, space, _umbral_ for neuron 1, space... _umbral_ for last neuron.

The 3. repeat for each layer. If there is more text, it is ignored, so you can make a for loop based on the number of layers given on line 1.

`entrada.txt` is a file that gives inputs for a number of Perceptron runs. Each line consists of space-separated double floating point numbers. The maximum line length is 120 characters, as defined as `MAX_LINE_LEN` in `perconst.h`

In addition, there are some CodeBlocks project files etc. This all was made with CodeBlocks 13.12 on LinuxMint 18.3.


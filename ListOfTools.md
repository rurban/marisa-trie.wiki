marisa-trie contains five command-line tool. Function tools, construction of a dictionary, search from the dictionary, and has become a dictionary of the benchmark. Each tool option (to display the help -h because there is), please be effectively utilized.

version: 0.1.5

# marisa-build

It is a tool to build a dictionary from the given key set of Libmarisa marisa::Trie::build() and corresponding.

If there is a non-option argument, it treats them as the name of the input file. If there is no specification of the input file, it's getting to read the key set from the standard input. In addition, if more than one input file is specified, you can build one of the dictionary by concatenating them. For input is a key set of newline-delimited, horizontal tab ( '\ t' for the line that contains), it has become to handle the end of the subsequent horizontal tab as the weight of the key.

The constructed dictionary will be written to the standard output unless otherwise specified. If you want to specify the destination of the file, you can either use a redirect, -o, --output please use the option.

```
$ Marisa - build - h 
Usage : marisa - build [ OPTION ] ...  [ FILE ] ... 

Options : 
  - n ,  - num - Tries = [ N ]   Limits the number of Tries to N ( default :  3 ) 
  - P ,  - patricia - trie build patricia Tries ( default ) 
  - P ,  - prefix - trie build prefix Tries 
  - T ,  - text - tail build a dictionary with text TAIL ( default ) 
  - b ,  - binary - tail build a dictionary with binary TAIL 
  - t ,  - without - tail build a dictionary without TAIL 
  - w ,  - weight - order Arranges Siblings in weight order ( default ) 
  - L ,  - label - order Arranges Siblings in label order 
  - O ,  - output = [ FILE ]   write Tries to FILE ( default : stdout ) 
  - h ,  - help            Print  this help
```

# marisa-lookup

It is a perfect match search to do tool. libmarisa of marisa :: Trie :: lookup () and I correspond.

In addition to options, it is adapted to receive the file name of the dictionary as an argument. If you do not have a dictionary specified, or Please note that handled as an error when multiple dictionary has been specified.

```
$ Marisa - lookup - h 
Usage : marisa - lookup [ OPTION ] ... DIC 

Options : 
  - M ,  - mmap - dictionary   use memory - mapped I / O to load a dictionary ( default ) 
  - r ,  - read - dictionary read an Entire dictionary into memory 
  - h ,  - help              Print  this help
```

# marisa-find

It is a tool to search for the key that matches the first part of the given string. libmarisa of marisa :: Trie :: find () I correspond with.

In addition to options, it is adapted to receive the file name of the dictionary as an argument. If you do not have a dictionary specified, or Please note that handled as an error when multiple dictionary has been specified.

```
$ Marisa - find - h 
Usage : marisa - find [ OPTION ] ... DIC 

Options : 
  - n ,  - max - num - results = [ N ]   Limits the number of results to N ( default :  10 ) 
                             0 :  no limit 
  - a ,  - find - all find all prefix keys ( default ) 
  - f ,  - find - first find a Shortest prefix key 
  - L ,  - find - last         find a Longest prefix key 
  - M ,  - mmap - dictionary   use memory - mapped I / O to load a dictionary ( default ) 
  - r ,  - read - dictionary read an Entire dictionary into memory 
  - h ,  - help              Print  this help
```

# marisa-predict

It is a tool to obtain the key that begins with the given string. libmarisa of marisa :: Trie :: predict () it corresponds with.

In addition to options, it is adapted to receive the file name of the dictionary as an argument. If you do not have a dictionary specified, or Please note that handled as an error when multiple dictionary has been specified.

```
$ Marisa - Predict - h 
Usage : marisa - Predict [ OPTION ] ... DIC 

Options : 
  - n ,  - max - num - results = [ N ]   Limits the number of Outputs to N ( default :  10 ) 
                             0 :  no limit 
  - D ,  - depth - first Predict keys in depth first order ( default ) 
  - b ,  - breadth - first Predict keys in breadth first order 
  - M ,  - mmap - dictionary   use memory - mapped I / O to load a dictionary ( default ) 
  - r ,  - read - dictionary read an Entire dictionary into memory 
  - h ,  - help              Print  this help
```

# marisa-benchmark

For a given key set, while changing the number of Tri, it is a tool to measure the size and build time and search time of the dictionary. What kind of settings can be used to determine appropriate.

If there is a non-option argument, it treats them as the name of the input file. If there is no specification of the input file, it's getting to read the key set from the standard input. In addition, if more than one input file is specified, perform the benchmark by connecting them. For input is a key set of newline-delimited, horizontal tab ( '\ t' for the line that contains), it has become to handle the end of the subsequent horizontal tab as the weight of the key.

```
$ Marisa - benchmark - h 
Usage : marisa - benchmark [ OPTION ] ...  [ FILE ] ... 

Options : 
  - N ,  - min - num - Tries = [ N ]   Limits the number of Tries to N ( default :  1 ) 
  - n ,  - max - num - Tries = [ N ]   Limits the number of Tries to N ( default :  10 ) 
  - P ,  - patricia - trie build patricia Tries ( default ) 
  - P ,  - prefix - trie build prefix Tries 
  - T ,  - text - tail build a dictionary with text TAIL ( default ) 
  - b ,  - binary - tail build a dictionary with binary TAIL 
  - t ,  - without - tail build a dictionary without TAIL 
  - w ,  - - weight - order Arrange Siblings in weight order ( default ) 
  - L ,  - label - order Arrange Siblings in label order 
  - I ,  - Predict - IDS     Get key IDs  in predictive searches ( default ) 
  - I ,  - Predict - STRS restore key Strings in predictive searches 
  - S ,  - Print - speed     Print speed [ 1000 keys / s ]  ( default ) 
  - s ,  - Print - time      Print time [ US / key ] 
  - h ,  - help            Print  this help
```
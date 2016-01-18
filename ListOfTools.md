_(Sorry, only roughly translated from japanese, original: https://code.google.com/p/marisa-trie/wiki/ListOfTools)_

marisa-trie contains five command-line tool. Function tools, construction of a dictionary, search from the dictionary, and has become a dictionary of the benchmark. Each tool option (to display the help -h because there is), please be effectively utilized.

version: 0.1.5

# marisa-build

It is a tool to build a dictionary from the given key set of Libmarisa marisa::Trie::build() and corresponding.

If there is a non-option argument, it treats them as the name of the input file. If there is no specification of the input file, it's getting to read the key set from the standard input. In addition, if more than one input file is specified, you can build one of the dictionary by concatenating them. For input is a key set of newline-delimited, horizontal tab ( '\t' for the line that contains), it has become to handle the end of the subsequent horizontal tab as the weight of the key.

The constructed dictionary will be written to the standard output unless otherwise specified. If you want to specify the destination of the file, you can either use a redirect, -o, --output please use the option.

```
$ marisa-build -h
Usage: marisa-build [OPTION]... [FILE]...

Options:
  -n, --num-tries=[N]  limits the number of tries to N (default: 3)
  -P, --patricia-trie  build patricia tries (default)
  -p, --prefix-trie    build prefix tries
  -T, --text-tail      build a dictionary with text TAIL (default)
  -b, --binary-tail    build a dictionary with binary TAIL
  -t, --without-tail   build a dictionary without TAIL
  -w, --weight-order   arranges siblings in weight order (default)
  -l, --label-order    arranges siblings in label order
  -o, --output=[FILE]  write tries to FILE (default: stdout)
  -h, --help           print this help
```

# marisa-lookup

It is a perfect match search to do tool. libmarisa of marisa :: Trie :: lookup () and I correspond.

In addition to options, it is adapted to receive the file name of the dictionary as an argument. If you do not have a dictionary specified, or Please note that handled as an error when multiple dictionary has been specified.

```
$ marisa-lookup -h
Usage: marisa-lookup [OPTION]... DIC

Options:
  -m, --mmap-dictionary  use memory-mapped I/O to load a dictionary (default)
  -r, --read-dictionary  read an entire dictionary into memory
  -h, --help             print this help
```

# marisa-find

It is a tool to search for the key that matches the first part of the given string. libmarisa of marisa :: Trie :: find () I correspond with.

In addition to options, it is adapted to receive the file name of the dictionary as an argument. If you do not have a dictionary specified, or Please note that handled as an error when multiple dictionary has been specified.

```
$ marisa-find -h
Usage: marisa-find [OPTION]... DIC

Options:
  -n, --max-num-results=[N]  limits the number of results to N (default: 10)
                             0: no limit
  -a, --find-all         find all prefix keys (default)
  -f, --find-first       find a shortest prefix key
  -l, --find-last        find a longest prefix key
  -m, --mmap-dictionary  use memory-mapped I/O to load a dictionary (default)
  -r, --read-dictionary  read an entire dictionary into memory
  -h, --help             print this help
```

# marisa-predict

It is a tool to obtain the key that begins with the given string. libmarisa of marisa :: Trie :: predict () it corresponds with.

In addition to options, it is adapted to receive the file name of the dictionary as an argument. If you do not have a dictionary specified, or Please note that handled as an error when multiple dictionary has been specified.

```
$ marisa-predict -h
Usage: marisa-predict [OPTION]... DIC

Options:
  -n, --max-num-results=[N]  limits the number of outputs to N (default: 10)
                             0: no limit
  -d, --depth-first      predict keys in depth first order(default)
  -b, --breadth-first    predict keys in breadth first order
  -m, --mmap-dictionary  use memory-mapped I/O to load a dictionary (default)
  -r, --read-dictionary  read an entire dictionary into memory
  -h, --help             print this help
```

# marisa-benchmark

For a given key set, while changing the number of Tri, it is a tool to measure the size and build time and search time of the dictionary. What kind of settings can be used to determine appropriate.

If there is a non-option argument, it treats them as the name of the input file. If there is no specification of the input file, it's getting to read the key set from the standard input. In addition, if more than one input file is specified, perform the benchmark by connecting them. For input is a key set of newline-delimited, horizontal tab ( '\t' for the line that contains), it has become to handle the end of the subsequent horizontal tab as the weight of the key.

```
$ marisa-benchmark -h
Usage: marisa-benchmark [OPTION]... [FILE]...

Options:
  -N, --min-num-tries=[N]  limits the number of tries to N (default: 1)
  -n, --max-num-tries=[N]  limits the number of tries to N (default: 10)
  -P, --patricia-trie  build patricia tries (default)
  -p, --prefix-trie    build prefix tries
  -T, --text-tail      build a dictionary with text TAIL (default)
  -b, --binary-tail    build a dictionary with binary TAIL
  -t, --without-tail   build a dictionary without TAIL
  -w, --weight-order   arrange siblings in weight order (default)
  -l, --label-order    arrange siblings in label order
  -I, --predict-ids    get key IDs in predictive searches (default)
  -i, --predict-strs   restore key strings in predictive searches
  -S, --print-speed    print speed [1000 keys/s] (default)
  -s, --print-time     print time [us/key]
  -h, --help           print this help
```
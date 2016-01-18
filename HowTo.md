It is a document about the basic usage of marisa-trie. _(roughly translated from japanese. Original: https://code.google.com/p/marisa-trie/wiki/HowTo)_

version: 0.1.5

# Compatibility

Since the marisa-trie 0.1.0 is backward compatible, dictionary that was constructed in 0.0.1 can also be used 0.1.0. For a dictionary that was constructed in 0.1.0, if TAIL is not a binary mode, you can use even 0.0.1. In addition, a dictionary of marisa-trie 0.1.1 because it is the same as 0.1.0, and can be used as it is.

dictionary format in marisa-trie 0.1.2 has been little change. Since compatibility is not, 0.0.1 and 0.1.0, it is not possible to use a dictionary that was constructed in 0.1.1. Reconstruction of the dictionary is required. In addition, marisa-trie 0.1.3, 0.1.4, 0.1.5 of the dictionary because it is the same as 0.1.2, and can be used as it is.

# Build + Install

## gcc
g++/clang++ and make as long as it is the environment that has been installed, configure and make , you can build, and install a combination of.

```
LDFLAGS=-L/opt/local/lib CC=clang-mp-3.7 CXX=clang++-mp-3.7 CXXFLAGS='-march=native' \
      ./configure --enable-ssse3 --enable-sse4_2

make 
make check 
sudo make install 
```

# Visual Studio

Visual Studio 2008 solution (.sln) and project (.vcproj) files for vs2008 are provided. 
If Visual Studio 2008 or later, vs2008 / vs2008.sln has become to be able to build it by simply opening it.

In Visual Studio 2008 and earlier environment, you need to create a new project. If you create a project, and I think that it can be built without any problems, but can not assert that because it does not try.

# Tools

Tools included in marisa-trie are `marisa-build`, `marisa-lookup`, `marisa-find`, `marisa-predict`, `marisa-benchmark` and work as follows.

```
# build a dictionary
$ gzip -cd jawiki-20110129-all-titles-in-ns0.gz | marisa-build > jawiki.dic
#keys: 1174430
#tries: 3
#nodes: 2316597
size: 6806033

# complete match search
$ marisa-lookup jawiki.dic
あ
2608    あ

# search for the key to be included in the first half of the input query
$ marisa-find jawiki.dic 
トライ
3 found
2490    ト       トライ
134510  トラ      トライ
510443  トライ     トライ

# tool to search for the key that begins with the input query 
$ marisa-predict -n 3 jawiki.dic
あ
2405 found
2608    あ       あ
137194  あい      あ
875067  あいち健康の森 あ

# measure the dictionary size and build and take time to search tools. 
$ gzip -cd jawiki-20110129-all-titles-in-ns0.gz | marisa-benchmark -n 3
#tries: 1 - 3
trie: patricia
tail: text
order: weight
predict: only IDs
#keys: 1174430
total length: 24438317
------+---------+---------+-------+-------+-------+-------+-------+-------
#tries    #nodes      size   build restore  lookup    find predict predict
                                                           breadth   depth
                   [bytes]   [K/s]   [K/s]   [K/s]   [K/s]   [K/s]   [K/s]
------+---------+---------+-------+-------+-------+-------+-------+-------
     1   1602151  10074222  305.05 1129.26 1003.79  910.41  869.95  804.40
     2   2136398   7355508  278.30  628.04  599.20  551.38  546.25  510.62
     3   2316597   6806033  266.92  556.60  531.42  497.64  487.32  458.76
------+---------+---------+-------+-------+-------+-------+-------+-------
```

A little more detailed description of each tool is in [ListOfTools](ListOfTools). Results of running against some of the key set the marisa-benchmark is in [BenchmarkResults](BenchmarkResults).

# Library

This is a sample code using `libmarisa`. In this sample, to build a dictionary that has registered four types of key, we have conducted a search from the dictionary that has been built.

```
// sample.cc
#include <iostream>
#include <string>
#include <vector>

// libmarisa の利用に必要なヘッダです．
#include <marisa.h>

int main() {
  // キー集合を整列しておく必要はなく，重複があっても特に問題ありません．
  // ただし，重複はキーの重みとして扱われるので，重複しているキーに対応する
  // ノードは前方に配置されやすくなります．
  std::vector<std::string> keys;
  keys.push_back("apple");
  keys.push_back("android");
  keys.push_back("market");
  keys.push_back("app");
  keys.push_back("android");

  // 辞書のクラスは marisa::Trie であり，build() という関数を使って辞書を
  // 構築するようになっています．第 1 引数はキー集合を渡すための引数，
  // 第 2 引数はキー ID を受け取るための引数です．キー ID が不要であれば，
  // 第 2 引数は省略することができます．
  marisa::Trie trie;
  std::vector<marisa::UInt32> key_ids;
  trie.build(keys, &key_ids);

  // lookup() はキー ID からキーを復元する関数であり，restore() はキーから
  // キー ID を得る関数です．
  std::cout << "lookup() and restore():\n";
  for (std::size_t i = 0; i < keys.size(); ++i) {
    std::cout << '(' << keys[i] << ", " << key_ids[i] << ") <-> ("
        << trie.lookup(keys[i]) << ", " << trie.restore(key_ids[i]) << ")\n";
  }
  std::cout << std::flush;

  // find() は第 1 引数として渡された文字列の前方部分列に一致するキーを検索する
  // 関数です．返り値は見つかったキーの数であり，各キーの ID は第 2 引数として
  // 渡したベクタの末尾に追加されます．
  std::cout << "find(\"apple\"):\n";
  std::vector<marisa::UInt32> found_key_ids;
  marisa::UInt32 num_keys = trie.find("apple", &found_key_ids);
  std::cout << num_keys << " keys found -";
  for (marisa::UInt32 i = 0; i < num_keys; ++i) {
    std::cout << " (" << found_key_ids[i] << ", "
        << trie.restore(found_key_ids[i]) << ')';
  }
  std::cout << std::endl;

  // predict() は第 1 引数として渡された文字列で始まるキーを検索する関数です．
  // 返り値は見つかったキーの数であり，各キーの ID および文字列は，それぞれ
  // 第 2 引数と第 3 引数に渡したベクタの末尾に追加されます．
  std::cout << "predict(\"a\"):\n";
  std::vector<std::string> found_keys;
  found_key_ids.clear();
  num_keys = trie.predict("a", &found_key_ids, &found_keys);
  std::cout << num_keys << " keys predicted - ";
  for (marisa::UInt32 i = 0; i < num_keys; ++i) {
    std::cout << " (" << found_key_ids[i] << ", "
        << trie.restore(found_key_ids[i]) << ')';
  }
  std::cout << std::endl;

  return 0;
}
```

When you build, you need to link the libmarisa. 
If you want to use the interface for the C language `-lstdc++` is also required.

```
$ g++ sample.cc -lmarisa

$ ./a.out
lookup() and restore():
(apple, 3) <-> (3, apple)
(android, 1) <-> (1, android)
(market, 0) <-> (0, market)
(app, 2) <-> (2, app)
(android, 1) <-> (1, android)
find("apple"):
2 keys found - (2, app) (3, apple)
predict("a"):
3 keys predicted -  (1, android) (2, app) (3, apple)
```

Detailed explanation about the library interface is in [LibraryInterface](LibraryInterface).

A easier C language wrapper is at https://github.com/polachok/marisa-trie-c, but you still need a C++ compiler
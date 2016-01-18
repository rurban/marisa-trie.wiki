In libmarisa there are interfaces for C and for C++. All functions have been implemented by C++, making it to the configuration of the interface for the C language as a wrapper for them are provided.

Version: 0.1.5

The interface for C++, when an error is detected, an exception ( marisa::Exception has become to throw). However, in the I/O std::iostream is std::ios_base::failure if it threw the other, and to the callback function std::bad_alloc or std::length_error case threw an exception other than, those exceptions Since not caught inside the library, you will need to deal with the caller.

On the other hand, in the interface for the C language, to catch the exception in the interior of the library, the error number ( Marisa_status making it to return). There is no such things as an exception reach to the caller. If any, it is a library bug.

# Exceptions

It is an exception class marisa :: Exception to, std :: exception the same as function what () In addition you have to have a, file name, line number, it has been designed to have the error number.

```
class Exception { 
 public : 
  Exception ( const  char  * filename ,  int line ,  Status status ); 
  Exception ( const  Exception  & EX ); 

  Exception  & operator = ( const  Exception  & rhs ); 

  name of // throws an exception file (__FILE__) I returns. 
  const  char  * filename ()  const ; 

  I will return the // line number that threw the exception (__LINE__). 
  int line ()  const ; 

  it will return the // error number. 
  Status status ()  const ; 

  I will return the string corresponding to the // error number. 
  // I simply call marisa_strerror (). 
  const  char  * what ()  const ; 
};
```

# Error number

List of error number, enumeration Marisa_status ( marisa :: Status is defined as a member of the same).

```
typedef  enum Marisa_status_ { 
  is an interface dedicated // C for the language, it will be returned when there is no problem. 
  MARISA_OK                =  0 , 

  is an interface dedicated for // C language, when you specify an invalid handle 
  is returned //. 
  MARISA_HANDLE_ERROR      =  1 , 

  the combination of the operations specified in the state of the // object indicates that it is not appropriate 
  is // errors. For example, trying to search for marisa :: Trie object before construction 
  will occur if you //. 
  MARISA_STATE_ERROR       =  2 , 

  is an error that occurs when the // argument is incorrect. A NULL pointer and out-of-range values 
  ​​might be generated when you pass as // argument. 
  MARISA_PARAM_ERROR       =  3 , 

  the // Basically, when a key set that is entered is too large, or the search results 
  is the error that occurs when a too large //. Instead of `std :: length_error ' 
  I'm using as //. 
  MARISA_SIZE_ERROR        =  4 , 

  is an error indicating that it has failed to secure // memory. 
  MARISA_MEMORY_ERROR      =  5 , 

  is an error indicating that it has failed to // input and output. 
  MARISA_IO_ERROR          =  6 , 

  it is an error that is not // assumed. There is a possibility, which is a library of bug. 
  MARISA_UNEXPECTED_ERROR =  7 
} Marisa_status ;
```

To be able to get the name from the error number, Marisa_strerror () offers a function called. Argument is MARISA_OK is the dull function of the degree of returning the if "MARISA_OK" it is, but I think that it is somewhat useful.
```
const  char  * Marisa_strerror ( Marisa_status status );
```

# Interface for C ++

When using the libmarisa is, Marisa.H to include the, marisa :: Trie it will be used a class called. Also, type (to be used as the ID of the key unsigned __int32 or uint32_t The), Marisa_uint32 and marisa :: UInt32 has given the alias. Below, marisa :: Trie has become a commentary. Corresponding header marisa / trie.h is.

constructor
```
Trie ();
```
marisa::Trie constructor simply initializes the member. Never throw an exception.

# Construction build ()
```
void build ( const  char  *  const  * keys , std :: size_t Num_keys , 
    const std :: size_t * Key_lengths = NULL , 
    const  double  * Key_weights = NULL , 
    UInt32  * Key_ids = NULL ,  int flags =  0 );
```
We will build a new dictionary. If it fails in the middle of the building to ensure the memory, or if the size of the dictionary is found to be greater than the upper limit (4GiB), do not make any changes to the object, it looks like throw an exception.

Arguments required to call, the first argument that specifies an array of key keys and, the second argument that specifies the number of key num_keys only. If you omit the other argument, to build a dictionary according to the default setting. build () Since so as to align the key inside, you do not need to advance alignment.

Of the third argument key_lengths are the arguments for specifying the length of each key. If omitted, or NULL if you pass, each key is 0 is treated as a string and terminate. 0 If you want to use as part of the key, Key_lengths must be specified.

Of the fourth argument key_weights are the arguments for specifying the weight of each key. If omitted, or NULL if you pass, to all of the key 1.0 it is given a weight of. Please note that the weight is added when the key is a duplicate. The weight of the keys, the arrangement order of node weight order ( MARISA_WEIGHT_ORDER is the value that is used only when the in). For example, by specifying the frequency of occurrence of each key, the easy transit node is positioned in front, it is possible to shorten the search time.

Of the fifth argument key_ids are the arguments for receiving the ID assigned to each key. If you specify a valid pointer, keys [I] ID of key_ids [i] is stored in. When the key ID is not required, omit the argument, NULL Please specify.

The sixth argument flags in, it looks like to specify the settings of the dictionary to build. If omitted, or 0 if you pass, the default settings are used. The possible values ​​are shown in the table below. For example, TAIL of the two-stage Patricia trie in binary mode, if the arrangement of the node is a combination of label order, 2 | MARISA_LABEL_ORDER | MARISA_PATRICIA_TRIE | MARISA_BINARY_TAIL Specify. Since the omitted part is adapted to fill with the default settings, it is okay just to specify the location where you want to change.

```
item	value	Overview
The number of Tri	0 - 255	It will specify the number of tri-that make up the dictionary. (Default: 3)
Tri-types	MARISA_PATRICIA_TRIE	It uses the Patricia trie. (Default)
MARISA_PREFIX_TRIE	It uses the prefix tri.
Kind of TAIL	MARISA_WITHOUT_TAIL	Do not use the TAIL.
MARISA_BINARY_TAIL	It uses the TAIL of binary mode.
MARISA_TEXT_TAIL	It uses the TAIL of text mode. (Default)
Placement order of nodes	MARISA_LABEL_ORDER	I will the placement order of the nodes on the label order.
MARISA_WEIGHT_ORDER	I will the placement order of the nodes in the order of weight. (Default)
```

For the number of Tri, although a dictionary the larger becomes smaller, there is a tendency that the search time will be worse. Default 3 is that the value has become the set suitable for building a dictionary from a set of words or short phrases. For example, if you want to register by connecting the heading language and part of speech, reading, when the key becomes complicated, 10 by specifying a large value of about, you may be able to further reduce the size of the dictionary. For the appropriate settings, is supplied with tool marisa-benchmark You can check using.

The kind of Tri Patricia trie ( MARISA_PATRICIA_TRIE ) and prefix tri ( MARISA_PREFIX_TRIE has two types of) are available, but it is basically excellence is more of Patricia trie. Dare reason to select a prefix trie rarely.

Kind of TAIL There are three types, but in many cases, text mode ( MARISA_TEXT_TAIL ) is the most excellent. 0 binary mode (as a valid configuration in the dictionary, such as including as part of the key MARISA_BINARY_TAIL but offers), because when text mode is disabled automatically switches to binary mode, always specify the text mode There is no problem Once you have. TAIL of use, not only the size of the dictionary can be reduced, because it also lead to the shortening of the search time, MARISA_WITHOUT_TAIL reason to select a rarely.

Arrangement order of the node is set to reflect the weights of the key arrangement of the nodes. MARISA_WEIGHT_ORDER By specifying the likely transit node is positioned in front, it is possible to shorten the search time. By passing the frequency and occurrence ratio of each key as weights, it is possible to be able to further reduce the search time. On the other hand, MARISA_LABEL_ORDER for, please use for example, if you want to receive the key to label the order as a search result.
```
void build ( const std :: vector < std :: string >  & keys , 
    std :: vector < UInt32 >  * Key_ids = NULL ,  int flags =  0 ); 
void build ( const std :: vector < std :: pair < std :: string ,  double >  >  & keys , 
    std :: vector < UInt32 >  * Key_ids = NULL ,  int flags =  0 );
```
It is in receipt of a key specification of the weight and the key ID only there is a difference of using STL container. For the setting of weight and a dictionary of key, please refer to the above commentary.

# Input and output
```
mmap () , map ()
bool mmap ( Mapper  * mapper ,  const  char  * filename , 
    long offset =  0 ,  int whence = SEEK_SET ); 
bool map ( const  void  * PTR , std :: size_t size ); 
bool map ( Mapper  & mapper );
```

Memory mapped I / O by I will restore the dictionary from the data that has been developed on the data and the memory allocated to the address space. Please be aware of the changes and the release of the memory data will lead to a fatal error.

mmap () is the address obtained by the file handle and Memory mapped I / O mapper looks like associate. Therefore, the caller is not only restored dictionary, mapper Please note also needs to be maintained.

offset and whence is, std :: fseek () plays the same role as the second argument and the third argument of.

load () , read ()
```
bool load ( const  char  * filename ,  long offset =  0 ,  int whence = SEEK_SET ); 
bool fread (:: FILE * file ); 
bool read ( int fd ); 
bool read ( std :: istream & stream ); 
bool read ( Reader  & Reader );
```
Enter the dictionary, such as from a file. To specify the input source, as well as file name, file descriptor and std :: FILE * , std :: ostream & also I can use.

offset and whence calls after you open the file std :: fseek () will be the second and third arguments of.

Save () , write ()
```
bool Save ( const  char  * filename ,  bool Trunc_flag =  true , 
    long offset =  0 ,  int whence = SEEK_SET )  const ; 
bool fwrite (:: FILE * file )  const ; 
bool write ( int fd )  const ; 
bool write ( std :: ostream & stream )  const ; 
bool write ( Writer  & Writer )  const ;
```
I will output the dictionary to a file, etc.. To specify the output destination, not only the file name, file descriptor and std :: FILE * , std :: istream & also you can use.

trunc_flag is a flag that specifies whether to truncate the file. The true long to perform the truncation, and false to override, leaving the old content if it is.

offset and whence calls after you open the file std :: fseek () will be the second and third arguments of.

Search
operator [] ()

```
std :: string  operator [] ( UInt32 key_id )  const ;
```
It will restore the key from the ID. Identity to restore () is. Each call std :: string because you create an object of, overhead will increase. If you repeatedly call, receive a second argument restore () Please consider using.
```
UInt32  operator [] ( const  char  * str )  const ; 
UInt32  operator [] ( const std :: string  & str )  const ;
```
It will ask for ID from the key. Identity is lookup () is.

restore ()
```
std :: string restore ( UInt32 key_id )  const ; 
void restore ( UInt32 key_id , std :: string  * key )  const ;
```

It will restore the key from the ID. When you specify a range of ID it will not come to throw an exception. std :: string returns the object but easy to use is the former, the overhead will be larger. When you focus on performance, please consider the latter use.

```
std :: size_t restore ( UInt32 key_id ,  char  * Key_buf , 
    std :: size_t Key_buf_size )  const ;
```
The key that was restored from ID Key_buf is stored in the area specified in, and returns the length of the key. key_buf_size if is large enough, after writing the key, as the terminal symbol 0 it has become so added. key_buf_size If you are missing, after a call key_buf but what is written on is undefined, the return value is guaranteed to be the length of the key. You can expand the area if needed, please consider to call again.

lookup ()
```
UInt32 lookup ( const  char  * str )  const ; 
UInt32 lookup ( const  char  * PTR , std :: size_t length )  const ; 
UInt32 lookup ( const std :: string  & str )  const ;
```
The specified string is to check whether the dictionary as a key, and if it is registered to return the ID of the key, and if it is not registered MARISA_NOT_FOUND ( NOTFOUND () returns the return value to the same) You.

find ()
```
std :: size_t find ( const  char  * str , 
    UInt32  * Key_ids , std :: size_t * Key_lengths , 
    std :: size_t Max_num_results )  const ; 
std :: size_t find ( const  char  * PTR , std :: size_t length , 
    UInt32  * Key_ids , std :: size_t * Key_lengths , 
    std :: size_t Max_num_results )  const ; 
std :: size_t find ( const std :: string  & str , 
    UInt32  * Key_ids , std :: size_t * Key_lengths , 
    std :: size_t Max_num_results )  const ;
```
You find the key that matches the front substring of the specified string. When you find a matching key, Key_ids and key_lengths is NULL if not, you can store the ID and length of the key to each. The number of keys found in the search is max_num_results when reaching the stops the search at that point, Max_num_results will return value. max_num_results when it did not reach, the number of the found key will be the return value.

```
std :: size_t find ( const  char  * str , 
    std :: vector < UInt32 >  * Key_ids = NULL , 
    std :: vector < std :: size_t >  * Key_lengths = NULL , 
    std :: size_t Max_num_results = MARISA_MAX_NUM_KEYS )  const ; 
std : : size_t find ( const  char  * PTR , std :: size_t length , 
    std :: vector < UInt32 >  * Key_ids = NULL , 
    std :: vector < std :: size_t >  * Key_lengths = NULL , 
    std :: size_t Max_num_results = MARISA_MAX_NUM_KEYS )  const ; 
std :: size_t find ( const std :: string  & str , 
    std :: vector < UInt32 >  * Key_ids = NULL , 
    std :: vector < std :: size_t >  * Key_lengths = NULL , 
    std :: size_t Max_num_results = MARISA_MAX_NUM_KEYS )  const ;
```
The ID and the length of the key key_ids and key_lengths there is only a difference of adding to the end of. max_num_results for or return values, please refer to the above commentary.

Find_first () , Find_last ()
```
UInt32 Find_first ( const  char  * str , 
    std :: size_t * key_length = NULL )  const ; 
UInt32 Find_first ( const  char  * PTR , std :: size_t length , 
    std :: size_t * key_length = NULL )  const ; 
UInt32 Find_first ( const std : : string  & str , 
    std :: size_t * key_length = NULL )  const ;
```
Find the key that matches the front substring of the specified string, the first one found (shortest) Returns the ID of the key. key_length is NULL if not, have come to be stored in the length of the found key. If not found, the return value MARISA_NOT_FOUND become, key_length does not change.

```
UInt32 Find_last ( const  char  * str , 
    std :: size_t * key_length = NULL )  const ; 
UInt32 Find_last ( const  char  * PTR , std :: size_t length , 
    std :: size_t * key_length = NULL )  const ; 
UInt32 Find_last ( const std : : string  & str , 
    std :: size_t * key_length = NULL )  const ;
```
Find the key that matches the front substring of the given string, and finally found (the longest) Returns the ID of the key. key_length is NULL if not, have come to be stored in the length of the found key. If not found, the return value MARISA_NOT_FOUND become, key_length does not change.

find_callback ()
```
// Bool callback (UInt32 key_id, std :: size_t key_length); 
template  < typename T > 
std :: size_t Find_callback ( const  char  * str , T callback )  const ; 
template  < typename T > 
std :: size_t Find_callback ( const  char  * PTR , std :: size_t length , 
    T callback )  const ; 
template  < typename T > 
std :: size_t Find_callback ( const std :: string  & str , T callback )  const ;
```
Find the key that matches the front substring of the given string, the callback function (each time the key is found callback calls the). The first is the argument of the key ID of the callback function, the second argument is passed the length of the key. In addition, the return value of the callback function is 0 or false if it is, I will suspend the search. find_callback () return value is the number of times that called the callback function.

predict ()
```
std :: size_t Predict ( const  char  * str , 
    UInt32  * Key_ids , std :: string  * keys , std :: size_t Max_num_results )  const ; 
std :: size_t Predict ( const  char  * PTR , std :: size_t length , 
    UInt32  * Key_ids , std :: string  * keys , std :: size_t Max_num_results )  const ; 
std :: size_t Predict ( const std :: string  & str , 
    UInt32  * Key_ids , std :: string  * keys , std :: size_t Max_num_results )  const ;
```
You find the key that starts with the specified string. When you find a matching key, Key_ids and keys is NULL and stores the key to restore the key ID unless, in each. The number of keys found in the search is max_num_results when reaching the stops the search at that point, Max_num_results will return value. max_num_results when it did not reach, the number of the found key will be the return value.

In fact, keys is NULL if predict_breadth_first () calls, and otherwise predict_depth_first () has become to call. keys Please note that as soon as in the search results order changes.

keys reason for switching the operation depending, in situations requiring only the key ID Predict_breadth_first () who is faster, in a situation that requires a key body predict_depth_first () because the person becomes faster.
```
std :: size_t Predict ( const  char  * str , 
    std :: vector < UInt32 >  * Key_ids = NULL , 
    std :: vector < std :: string >  * keys = NULL , 
    std :: size_t Max_num_results = MARISA_MAX_NUM_KEYS )  const ; 
std : : size_t Predict ( const  char  * PTR , std :: size_t length , 
    std :: vector < UInt32 >  * Key_ids = NULL , 
    std :: vector < std :: string >  * keys = NULL , 
    std :: size_t Max_num_results = MARISA_MAX_NUM_KEYS )  const ; 
std :: size_t Predict ( const std :: string  & str , 
    std :: vector < UInt32 >  * Key_ids = NULL , 
    std :: vector < std :: string >  * keys = NULL , 
    std :: size_t Max_num_results = MARISA_MAX_NUM_KEYS )  const ;
```
The key to restore the key ID Key_ids and keys there is only a difference of adding to the end of. max_num_results for or return values, please refer to the above commentary.

predict_breadth_first ()
When you want to restore a key or when depth priority of ID is wanted, below predict () Please use.
```
std :: size_t Predict_breadth_first ( const  char  * str , 
    UInt32  * Key_ids , std :: string  * keys , std :: size_t Max_num_results )  const ; 
std :: size_t Predict_breadth_first ( const  char  * PTR , std :: size_t length , 
    UInt32  * Key_ids , std :: string  * keys , std :: size_t Max_num_results )  const ; 
std :: size_t Predict_breadth_first ( const std :: string  & str , 
    UInt32  * Key_ids , std :: string  * keys , std :: size_t Max_num_results )  const ; 

std :: size_t Predict_breadth_first ( const  char  * str , 
    std :: vector < UInt32 >  * Key_ids = NULL , 
    std :: vector < std :: string >  * keys = NULL , 
    std :: size_t Max_num_results = MARISA_MAX_NUM_KEYS )  const ; 
std :: size_t Predict_breadth_first ( const  char  * PTR , std :: size_t length , 
    std :: vector < UInt32 >  * Key_ids = NULL , 
    std :: vector < std :: string >  * keys = NULL , 
    std :: size_t Max_num_results = MARISA_MAX_NUM_KEYS )  const ; 
std :: size_t Predict_breadth_first ( const std :: string  & str , 
    std :: vector < UInt32 >  * Key_ids = NULL , 
    std :: vector < std :: string >  * keys = NULL , 
    std :: size_t Max_num_results = MARISA_MAX_NUM_KEYS )  const ;
```
You find the key that starts with the specified string. The role of the arguments and return values, Predict () Please refer to the commentary of.

After exploring according to the specified string, it is possible to search for a try in the breadth-first, it lists the ID of the corresponding key. In order to search the breadth-first, key ID There are features that are listed in ascending order.

keys is NULL if predict_depth_first () works faster than, but if this is not the case, in order to restore the key from the key ID, efficiency is significantly reduced. In a situation that must restore the key, Predict_depth_first () Please consider using.

predict_depth_first ()
```
std :: size_t Predict_depth_first ( const  char  * str , 
    UInt32  * Key_ids , std :: string  * keys , std :: size_t Max_num_results )  const ; 
std :: size_t Predict_depth_first ( const  char  * PTR , std :: size_t length , 
    UInt32  * Key_ids , std :: string  * keys , std :: size_t Max_num_results )  const ; 
std :: size_t Predict_depth_first ( const std :: string  & str , 
    UInt32  * Key_ids , std :: string  * keys , std :: size_t Max_num_results )  const ; 

std :: size_t Predict_depth_first ( const  char  * str , 
    std :: vector < UInt32 >  * Key_ids = NULL , 
    std :: vector < std :: string >  * keys = NULL , 
    std :: size_t Max_num_results = MARISA_MAX_NUM_KEYS )  const ; 
std :: size_t Predict_depth_first ( const  char  * PTR , std :: size_t length , 
    std :: vector < UInt32 >  * Key_ids = NULL , 
    std :: vector < std :: string >  * keys = NULL , 
    std :: size_t Max_num_results = MARISA_MAX_NUM_KEYS )  const ; 
std :: size_t Predict_depth_first ( const std :: string  & str , 
    std :: vector < UInt32 >  * Key_ids = NULL , 
    std :: vector < std :: string >  * keys = NULL , 
    std :: size_t Max_num_results = MARISA_MAX_NUM_KEYS )  const ;
```
You find the key that starts with the specified string. The role of the arguments and return values, Predict () Please refer to the commentary of.

After exploring according to the specified string, it is possible to explore the Tri in depth priority, list the ID of the corresponding key. Because it can be restored at the same time key and try the search, keys is NULL when not predict_breadth_first () works faster than.

predict_callback ()
```
// Bool callback (UInt32 key_id, const std :: string & key); 
template  < typename T > 
UInt32 Predict_callback ( const  char  * str , T callback )  const ; 
template  < typename T > 
UInt32 Predict_callback ( const  char  * PTR , std :: size_t length , 
    T callback )  const ; 
template  < typename T > 
UInt32 Predict_callback ( const std :: string  & str , T callback )  const ;
```
Find the key that starts with the specified string, the callback function (in each occurrence of the corresponding key callback call the). The first is the argument of the key ID of the callback function, the second argument is passed is restored key. In addition, the return value of the callback function is 0 or false if it is, I will suspend the search. predict_callback () return value is the number of times that called the callback function.

Other
empty ()
```
bool empty ()  const ;
```
Dictionary Returns whether empty. The number of keys that have been registered is 0 even, as long as it is a pre-built dictionary, the return value is false will. empty () return value of true if, search it is impossible state.

Num_tries () , Num_keys () , num_nodes () , size ()
```
std :: size_t Num_tries ()  const ; 
std :: size_t Num_keys ()  const ; 
std :: size_t num_nodes ()  const ; 
std :: size_t size ()  const ;
```
In order from the top, I will return the number of tri-that make up the dictionary, the number of keys that are registered in the dictionary, the number of nodes that make up the dictionary, the size at the time of output (in bytes).

clear () , swap ()
```
void clear ();
```
Discard the contents of the dictionary, to return to the initial state. In fact, you can create a new object, it looks like to replace the object and the contents of the current object.

```
void swap ( Trie  * rhs );
```
It will replace the contents of the object. rhs as long as does not point to an invalid address, the exception does not occur.

NOTFOUND () , mismatch ()
```
static  UInt32 NOTFOUND (); 
static std :: size_t mismatch (); 

#define MARISA_UINT32_MAX (( Marisa_uint32 ) - 1 ) 
#define MARISA_NOT_FOUND MARISA_UINT32_MAX 
#define MARISA_MISMATCH MARISA_UINT32_MAX
```
notfound () and mismatch () , respectively MARISA_NOT_FOUND and MARISA_MISMATCH I returns. notfound () and MARISA_NOT_FOUND please decide, depending on the mood and I use either.

MARISA_NOT_FOUND is a constant that indicates that that did not find the key that corresponds to the conditions. On the other hand, MARISA_MISMATCH is a constant that is used in the interior of the library, at present, there is no opportunity to use outside.

# Interface for C language

When you use the interface for the C language, Marisa.H Include the. option (to link the library for C ++ in gcc -lstdc ++ Please note) is required.

Structure corresponding to the dictionary marisa_trie is, but since has become an incomplete type, Marisa_trie it is not possible to define a variable of type. marisa_trie * as a handle, I'm getting to perform, such as a dictionary of building and search and input and output. Also, most of the function, error number ( Marisa_status returns). MARISA_OK Please note that refers to the failure of the function other than.

# Initialization and termination processing
```
Marisa_status Marisa_init ( Marisa_trie ** h );
```
Create a dictionary of the object, a pointer to the new object * h and then stored in. At the time of the call * h == NULL Please note that become unless error. As for the object that you created, Marisa_end () must be destroyed by.

marisa_trie because of incomplete type, Marisa_trie it is not possible to define a variable of type. Such as a dictionary of building and search and input and output, all operations marisa_init () has been adapted to make use of the object that was created by.

```
Marisa_status Marisa_end ( Marisa_trie * h );
```
marisa_init () it will destroy the objects that have been created by.

# Construction
```
Marisa_status Marisa_build ( Marisa_trie * h ,  const  char  *  const  * keys , 
    size_t Num_keys ,  const size_t * Key_lengths ,  const  double  * Key_weights , 
    Marisa_uint32 * Key_ids ,  int flags );
```
marisa :: Trie :: build () and I support. Instead of the exception marisa_status only there is a difference that returns a, handling and operation of the arguments are the same.

# Input and output
```
Marisa_status Marisa_mmap ( Marisa_trie * h ,  const  char  * filename , 
    long offset ,  int whence ); 
Marisa_status Marisa_map ( Marisa_trie * h ,  const  void  * PTR , size_t size ); 

Marisa_status Marisa_load ( Marisa_trie * h ,  const  char  * filename , 
    long offset ,  int whence ); 
Marisa_status Marisa_fread ( Marisa_trie * h , FILE * file ); 
Marisa_status Marisa_read ( Marisa_trie * h ,  int fd ); 

Marisa_status Marisa_save ( const Marisa_trie * h ,  const  char  * filename , 
    int Trunc_flag ,  long offset ,  int whence ); 
Marisa_status Marisa_fwrite ( const Marisa_trie * h , FILE * file ); 
Marisa_status Marisa_write ( const Marisa_trie * h ,  int fd );
```
marisa :: Trie each and member function of I supports. However, std :: istream & , std :: ostream & There is no function that receives.

Search
```
Marisa_status Marisa_restore ( const Marisa_trie * h , Marisa_uint32 key_id , 
    char  * Key_buf , size_t Key_buf_size , size_t * key_length );
```
marisa :: Trie :: restore () and I support. However, the length of the restored key * key_length There is a difference and that is stored in.

```
Marisa_status Marisa_lookup ( const Marisa_trie * h , 
    const  char  * PTR , size_t length , Marisa_uint32 * key_id );
```
marisa :: Trie :: lookup () and I support. However, the ID of the found key * key_id there is a difference that is stored in.

```
Marisa_status Marisa_find ( const Marisa_trie * h , 
    const  char  * PTR , size_t length , 
    Marisa_uint32 * Key_ids , size_t * Key_lengths , 
    size_t Max_num_results , size_t * NUM_RESULTS );
```
marisa :: Trie :: find () and I support. However, the number of the found key * num_results there is a difference that is stored in.

```
Marisa_status Marisa_find_first ( const Marisa_trie * h , 
    const  char  * PTR , size_t length , 
    Marisa_uint32 * key_id , size_t * key_length ); 

Marisa_status Marisa_find_last ( const Marisa_trie * h , 
    const  char  * PTR , size_t length , 
    Marisa_uint32 * key_id , size_t * key_length );
```
marisa :: Trie :: Find_first () , marisa :: Trie :: Find_last () it is corresponding with. However, the ID of the found key * key_id there is a difference that is stored in.

```
Marisa_status Marisa_find_callback ( const Marisa_trie * h , 
    const  char  * PTR , size_t length , 
    int  (* callback ) ( void  *, Marisa_uint32 , size_t ), 
    void  * First_arg_to_callback );
```
marisa :: Trie :: find_callback () and I support. However, any of the pointer (to the callback function first_arg_to_callback it's getting to pass a). In addition, there is a difference that does not return a number of calls to the call-back function.

```
Marisa_status Marisa_predict ( const Marisa_trie * h , 
    const  char  * PTR , size_t length , Marisa_uint32 * Key_ids , 
    size_t Max_num_results , size_t * NUM_RESULTS ); 

Marisa_status Marisa_predict_breadth_first ( const Marisa_trie * h , 
    const  char  * PTR , size_t length , Marisa_uint32 * Key_ids , 
    size_t Max_num_results , size_t * NUM_RESULTS ); 

Marisa_status Marisa_predict_depth_first ( const Marisa_trie * h , 
    const  char  * PTR , size_t length , Marisa_uint32 * Key_ids , 
    size_t Max_num_results , size_t * NUM_RESULTS );
```
marisa :: Trie :: predict () and I support. However, the number of the found key * num_results there is a difference that is stored in.

```
Marisa_status Marisa_predict_callback ( const Marisa_trie * h , 
    const  char  * PTR , size_t length , 
    int  (* callback ) ( void  *, Marisa_uint32 ,  const  char  *, size_t ), 
    void  * First_arg_to_callback );
```
marisa :: Trie :: predict_callback () and I support. However, any of the pointer (the callback function first_arg_to_callback it becomes to pass a), representation of the string const char * and a size_t is changing to a set of. In addition, there is a difference that does not return a number of calls to the call-back function.

# Other
```
size_t Marisa_get_num_tries ( const Marisa_trie * h ); 
size_t Marisa_get_num_keys ( const Marisa_trie * h ); 
size_t Marisa_get_num_nodes ( const Marisa_trie * h ); 
size_t Marisa_get_total_size ( const Marisa_trie * h );
```
In order from the top, I will return the number of tri-that make up the dictionary, the number of keys that are registered in the dictionary, the number of nodes that make up the dictionary, the size at the time of output (in bytes). However, h == NULL when the 0 I'm getting in return.

```
Marisa_status Marisa_clear ( Marisa_trie * h );
```
Discard the contents of the dictionary, to return to the initial state. Since the object is valid, Marisa_end () requires an end processing by.

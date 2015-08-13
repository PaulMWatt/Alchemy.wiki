# Welcome to the Alchemy wiki!

## What is Network Alchemy?
A portable C++ framework that robustly processes network messages and structured data. 

This is an open source project that encourages feedback and contributions by others that want to participate. Our primary goal is to build tools to make life of a network software engineer easier. However, Alchemy is capable of much more, even in this early stage of development.

The original framework with core Hg and Carbon functionality is written in C++ and requires a solid C++98 compiler with the TR1 extensions. However, I have converted current development to modern C++ in order to take advantage of many of the new features provided by the language. Two of the most compelling features are variadic templates and move semantics. A 25% increase in performance was realized by the library with the conversion to modern C++. 

I will continue to maintain and fix defects that are discovered in the classic C++ implementation, however, most new features will only appear on the master branch, which uses modern C++.

## What's Up With the Theme?
Alchemy is the re-imagined and development of a separate project that was solely focused on the processing of network messages. I named that project _Mercury, Messenger of the Gods_. I only had a brief amount of time to develop that concept and it's features were minimal. However, I received a great amount of feedback regarding Mercury. 

With the help of the feedback, and witnessing how the original concept was used, I envisioned suite of independent tools that could be combined to help simplify network data processing. Rather than continuing with the naming scheme of Mythical Roman Gods, I liked the thought of using the names of chemical elements. This library is built upon a core of C++ Template Meta-Programming, which is still considered by many to be a bit raw and mystical. Hence the name, _Alchemy_.

## Pb (Lead)
Pb contains the basic type declarations template meta-programming utilities that much of Alchemy will be built upon. One of the ultimate goals of alchemists was to find a way to convert Lead into Gold and Silver. After that... the metaphor breaks down. However, it has provided the foundation for which all other tools in Alchemy are built upon. 

Core meta-programming utilities that are not provided by the C++ Standard Library TR1 will be accessible through Pb.

### Why not use _Boost_ for C++?
I love _Boost_ for C++; I use it when ever I have the opportunity. However, there are very few components that are implemented in _Boost_, even in the TMP section that could replace something found in Pb. I prefer to not reinvent the wheel, and I also try not to add dependencies when they are not necessary.

Most importantly, to increase the audience of developers that can use Alchemy, I did not want to become dependent upon _Boost_. Many industries have tight regulations on open source software and how it can be incorporated into commercial and government systems. By reducing the dependencies required to use Alchemy, I hope to increase audience of developers that can benefit from these tools.

## Hg (Mercury)
Hg defines and processes portable structured data formats. Hg creates ABI consistent definitions that are compatible to the bit-level. These structured definitions facilitate the population of the data in the memory buffers for inter-process communication, file and network transfer, and even direct memory access mapping. These are the tasks that a Hg message can automatically manage:

* A natural struct-type syntax is created for users of Hg messages. 
* Byte-alignment processing is completely transparent to application level users.
* Byte-order conversion utilities are automatically generated for proper conversion between host, network, big-endian and little-endian byte formats for transport developers.
* Bit-field manipulation is portable with Hg.
* Messages with nested sub-structures are supported.
* Sequences of elements of both fixed-size (arrays) and dynamically-sized (vectors) are supported.
* Optional field members that are not guaranteed to be present when a message is received.

Message structure definitions are created with the use of the MACROs in the list below. Refer to the appropriate MACROs documentation for details on correct usage:

* ALCHEMY_STRUCT(STRUCT_NAME, DATUM...)
* ALCHEMY_DATUM(TYPE,NAME)
* ALCHEMY_ARRAY(TYPE,COUNT,NAME)
* ALCHEMY_ALLOC(TYPE,COUNT,NAME)
* ALCHEMY_ALLOC_EX(TYPE,ALLOCATOR,COUNT,NAME)
* ALCHEMY_DATUM_OPT(TYPE,EXISTS,NAME)
* ALCHEMY_ARRAY_OPT(TYPE,COUNT,EXISTS,NAME)
* ALCHEMY_ALLOC_OPT(TYPE,COUNT,EXISTS,NAME)
* ALCHEMY_ALLOC_EX_OPT(TYPE,ALLOCATOR,COUNT,EXISTS,NAME)

## C (Carbon)
Carbon provides C-linkable API generation facilities based upon the same Alchemy format definitions that are used to generate the Hg structures for C++.

The preprocessor has been utilized to generate definitions that are compatible with C. A Mercury library can now be generated and configured to generate Carbon definitions as well. All of the power and speed of the Hg messages will be compiled into a library that exports C-linkable interfaces, as well as C-style structures to access the data.

This library will allow any language that is capable of importing a C-library to take advantage of Hg message serialization support. More details will soon follow regarding documentation and usage examples.




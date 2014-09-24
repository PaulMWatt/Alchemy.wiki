# Welcome to the Alchemy wiki!

## What is Network Alchemy?
A portable C++ framework that robustly processes network messages and structured data. 

This is an open source project that encourages feedback and contributions by others that want to participate. Our primary goal is to build tools to make life of a network software engineer easier. However, Alchemy is capable of much more, even in this early stage of development.

This framework is written in C++ and requires a solid C++98 compiler with the TR1 extensions. Alchemy is organized as a series of small tools and libraries. The core components of Alchemy are Mercury (Hg) and Lead (Pb). These two library components will most likely be required dependencies for future libraries. However, the general design goal is to create additional components that are independent of each other, and only require the C++ Standard Library TR1. 

## What's Up With the Theme?
Alchemy is the re-imagined and development of a separate project that was solely focused on the processing of network messages. I named that project _Mercury, Messenger of the Gods_. I only had a brief amount of time to develop that concept and it's features were minimal. However, I received a great amount of feedback regarding Mercury. 

With the help of the feedback, and witnessing how the original concept was used, I envisioned suite of independent tools that could be combined to help simplify network data processing. Rather than continuing with the naming scheme of Mythical Roman Gods, I liked the thought of using the names of chemical elements. This library is built upon a core of C++ Template Meta-Programming, which is still considered by many to be a bit raw and mystical. Hence the name, _Alchemy_.

## Pb (Lead)
How boring. Do not be so quick to judge. Pb contains the template meta-programming utilities that much of Alchemy will be built upon. One of the ultimate goals of alchemists was to find a way to convert Lead into Gold and Silver. After that... the metaphor breaks down. However, it has provided the foundation for which all other tools in Alchemy are built upon. 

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

Message structure definitions are created with the use of the MACROs in the list below. Refer to the appropriate MACROs documentation for details on correct usage:

* HG_BEGIN_FORMAT(TYPE_LIST)
* HG_DATUM(TYPE,NAME)
* HG_ARRAY(TYPE,COUNT,NAME)
* HG_DYNAMIC(TYPE,COUNT,NAME)
* HG_ALLOCATOR(TYPE,ALLOCATOR,COUNT,NAME)
* HG_END_FORMAT





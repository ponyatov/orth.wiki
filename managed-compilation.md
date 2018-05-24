If you concerned about the productivity and robustness of final software product, still having full [[power of pure dynamic script language]], you can use method I call [[managed compilation]].
It is some variant of [[Dynamic compilation]], when you have a **compiler in form of ordinary library** or some software component in a big system, which **let you (re)compile selected parts of the system in runtime**.

The difference is [[cross-compiler]] ability, important in system use for embedded applications development (IoT devices, SmartHome, HobbyPLC,..) based on low-end [[Cortex-M]] microcontrollers. [[Dynamic compilation]] targets on **system self-modification** with JIT speedup, but [[managed compilation]] targets on **cross-compiling**. Resulting object code isolated from the _instrumental system_, and in common case can be built for any _target system_ with arbitrary hardware architecture.

You have full control of compilation process, can generate parts of a specification of target software, have access to all internal data structures of a compiler, and can use the full power of [[metaprogramming]].

**_Managed compilation_ is a process when **metaprogram** builds target software system executable code _by calling compiler framework_ (LLVM) or autogenerates source code in some mainstream language can be compiled statically.**

For a first look, it seems to be much simpler just write target program by hands. But nowadays we have big problems with portability and software resources required for huge multiplatform frameworks like Qt, GTK,.. or portable virtual machines and Java hell. Modern commercial software systems require native applications for big three (Win/Linux/MacOS), mobile (iOS/Android), Web and embedded (control systems, SmartHome, IoT).

Managed compilation implemented for some flexible programming language can be the answer. The (meta)language must support full-sized OOP to let us use **inheritable application templates** and helpers, to hide the complexity of pure metaprogramming.

So I choose some sort of FORTH-like language as it can be easily implemented in a few weeks from scratch. It is not classical FORTH, as I target on more high-level model operates on objects. The Factor language has a feel of this. But I implement my own stack Virtual Machine written in Python. I want to mix 
* FORTH simplicity and [[concatenative programming language]] model
* SmallTalk [[live object system]] with extra scalable [[message passing]] paradigm
* maybe Erlang distributed [[actor model]]
* [[knowledge database]] (KB) mixes Minsky frames, hypergraph database representation, and inference engine
* [[dynabook]]-inspired documenting system lets to work with huge amount of tiny interlinked documentation elements
* [[fuzzy search engine]] allows to lookup over KB and documentation by given search patterns

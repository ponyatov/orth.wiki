If you concerned about the productivity and robustness of final software product, still having full [[power of pure dynamic script language]], you can use method I call [[managed compilation]].
It is some variant of [[Dynamic compilation]], when you have a **compiler in form of ordinary library** or some software component in a big system, which **let you (re)compile selected parts of the system in runtime**.

The difference is [[cross-compiler]] ability, important in system use for embedded applications development (IoT devices, SmartHome, HobbyPLC,..) based on low-end [[Cortex-M]] microcontrollers. [[Dynamic compilation]] targets on **system self-modification** with JIT speedup, but [[managed compilation]] targets on **cross-compiling**. Resulting object code isolated from the _instrumental system_, and in common case can be built for any _target system_ with arbitrary hardware architecture.


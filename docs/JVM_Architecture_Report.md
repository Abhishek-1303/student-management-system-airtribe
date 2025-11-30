# JVM Architecture Report

## Diagram of JVM Architecture

![JVM-Architecture-Diagram.png](JVM-Architecture-Diagram.png)
## Components explanation
1. **Class Loader Subsystem**
    - Responsible for loading `.class` files into the JVM.
    - Follows delegation model (bootstrap -> extension -> application).
    - Produces `Class` objects and places class metadata in the Method Area.

2. **Runtime Data Areas**
    - **Method Area**: stores class-level information (bytecode, static variables, method area structures).
    - **Heap**: runtime memory for objects; managed by GC.
    - **Java Stack**: per-thread stack; each frame holds local variables, operand stack, and reference to runtime constant pool.
    - **PC Register**: per-thread program counter for current instruction address.
    - **Native Method Stack**: for native (JNI) method calls.

3. **Execution Engine**
    - **Interpreter**: reads bytecode and executes it instruction-by-instruction. Good for startup speed.
    - **JIT Compiler**: compiles "hot" bytecode to native machine code at runtime (improves performance). Examples: C2 in HotSpot, Graal JIT.
    - **Garbage Collector**: reclaims unused objects (various algorithms/collectors available).

## JIT Compiler vs Interpreter
- **Interpreter**:
    - Executes bytecode directly by interpreting instructions.
    - Pros: lower startup latency, simpler.
    - Cons: slower execution for frequently run code.
- **JIT Compiler**:
    - Dynamically compiles frequently executed methods into native code.
    - Pros: much faster for hot paths; can apply aggressive optimizations.
    - Cons: compilation overhead, memory for native code.

## Bytecode execution process
1. Java source (.java) -> `javac` compiles to bytecode (.class).
2. Class Loader loads bytecode into JVM.
3. Bytecode is placed in Method Area; runtime objects created on Heap.
4. Interpreter executes bytecode; HotSpot monitors execution frequency.
5. Hot methods are JIT-compiled to native machine code.
6. Garbage collector reclaims unreachable objects on the heap.

## "Write Once, Run Anywhere" principle
- Java source compiles to platform-neutral bytecode executed by the JVM.
- JVM implementations exist for multiple platforms (Windows, macOS, Linux).
- As long as a platform has a compliant JVM, the same `.class` or JAR runs unchanged, achieving portability.


# 01. Java Basics, Types & Memory Fundamentals

## 1. How Java Code Runs

```mermaid
flowchart LR
    Src["Hello.java"] -->|javac| Byte["Hello.class (bytecode)"]
    Byte --> CL["ClassLoader + Verifier"]
    CL --> Interp["Interpreter"]
    Interp -->|hot code| JIT["JIT Compiler (C1 / C2)"]
    JIT --> Native["Native Machine Code"]
```

- **Compile-time vs runtime**: `javac` performs syntax, type, and definite-assignment checks, emitting platform-independent bytecode (`.class`).
- **Write once, run anywhere**: The JVM executes bytecode via interpretation, profiling hot paths, and JIT-compiling them into CPU-specific machine code.
- **Small detail**: Starting in Java 11 (JEP 330), you can run a single file directly with `java Hello.java` (in-memory compilation). In Java 21+, instance `main` and unnamed classes are previewed, and standardized in Java 25 (`void main() { IO.println("hi"); }`).

---

## 2. Primitives vs Reference Types

Java has **8 primitive types** (stored by value) and **reference types** (variables hold a reference/pointer to an object on the heap).

| Type | Size | Range / Precision | Default (field) |
|---|---|---|---|
| `byte` | 8-bit | -128 to 127 | `0` |
| `short` | 16-bit | -32,768 to 32,767 | `0` |
| `int` | 32-bit | -2³¹ to 2³¹ - 1 (~±2.14B) | `0` |
| `long` | 64-bit | -2⁶³ to 2⁶³ - 1 | `0L` |
| `float` | 32-bit IEEE 754 | ~6–7 decimal digits | `0.0f` |
| `double` | 64-bit IEEE 754 | ~15–16 decimal digits | `0.0d` |
| `char` | 16-bit unsigned | `'\u0000'` to `'\uffff'` (UTF-16 code unit) | `'\u0000'` |
| `boolean` | JVM-dependent | `true` / `false` | `false` |

### Subtle Details & Gotchas

1. **Integer overflow is silent**:
   ```java
   int max = Integer.MAX_VALUE; // 2_147_483_647
   System.out.println(max + 1); // -2_147_483_648 (wraps around!)
   int safe = Math.addExact(max, 1); // throws ArithmeticException
   ```
2. **Binary floating-point is not exact decimal**:
   ```java
   System.out.println(0.1 + 0.2 == 0.3); // false (0.30000000000000004)
   // Use BigDecimal with String constructor for money:
   BigDecimal sum = new BigDecimal("0.1").add(new BigDecimal("0.2")); // 0.3
   ```
   Never use `new BigDecimal(0.1)` — that preserves the binary float error!
3. **Numeric promotion in expressions**:
   `byte + byte` produces an `int`, so `byte c = a + b;` fails to compile without a cast `(byte) (a + b)`. Compound assignment `a += b;` inserts an implicit narrowing cast!
4. **Autoboxing & Integer Cache Trap**:
   ```java
   Integer a = 127, b = 127;
   System.out.println(a == b); // true (cached -128..127)
   Integer x = 128, y = 128;
   System.out.println(x == y); // false (different objects!)
   System.out.println(x.equals(y)); // true (always use .equals for wrappers)
   ```
   Unboxing a `null` wrapper throws `NullPointerException`.
5. **Local variables have NO default values**:
   Instance/static fields are zero-initialized; local variables must be *definitely assigned* before reading or the compiler rejects the code.
6. **Java is ALWAYS pass-by-value**:
   For objects, the *reference* is copied by value. You can mutate the object's fields through the copy, but reassigning the parameter does **not** change the caller's variable.
7. **`var` (Local Variable Type Inference, Java 10+)**:
   - Works only for local variables with an initializer (not fields, parameters, or return types).
   - It is **statically typed** — inferred once at compile time.
   - Cannot be initialized to `null` (`var x = null;` does not compile).
   - `var list = new ArrayList<String>();` is clear; `var x = compute();` can hurt readability.

---

## 3. Operators & Evaluation Details

- **Short-circuit vs eager**: `&&` and `||` short-circuit; `&` and `|` on booleans evaluate *both* sides.
- **Bitwise shifts**:
  - `<<` left shift
  - `>>` signed (arithmetic) right shift (preserves sign bit)
  - `>>>` unsigned (logical) right shift (fills left with `0` — useful for `(low + high) >>> 1` to avoid overflow in binary search!)
- **Evaluation order**: Left-to-right for operands in Java (unlike C/C++). Still, never write expressions with side effects like `i = i++`.
- **String concatenation**: `1 + 2 + "3"` is `"33"`, while `"1" + 2 + 3` is `"123"`.

---

## 4. Strings, String Pool & Builders

- `String` is **immutable** and `final`. Since Java 9 (Compact Strings), it uses a `byte[]` with a `coder` flag (LATIN-1 uses 1 byte/char; UTF-16 uses 2 bytes/char), cutting memory roughly in half for ASCII text.
- **String Pool** (lives in the heap since Java 7):
  ```java
  String s1 = "java";           // pooled literal
  String s2 = "java";           // same pooled object
  String s3 = new String("java"); // NEW heap object wrapping the same value
  System.out.println(s1 == s2); // true
  System.out.println(s1 == s3); // false
  System.out.println(s1 == s3.intern()); // true
  ```
- **Concatenation in loops**:
  Use `StringBuilder` (fast, non-synchronized). `StringBuffer` is synchronized (legacy — rarely needed). Inside a single expression, modern `javac` uses `invokedynamic` (`StringConcatFactory`), so `"a" + b + "c"` is already fast.
- **Unicode nuance**: `char` is a UTF-16 code unit, NOT always a full Unicode character (emojis like 😀 take 2 `char`s — a surrogate pair). Use `str.codePointCount(0, str.length())` or `str.codePoints()` for true character count.
- **Useful Java 11+ String methods**: `isBlank()`, `strip()` (Unicode-aware vs `trim()` which only strips `<= '\u0020'`), `lines()`, `repeat(n)`, `indent(n)`, `formatted(...)`.

---

## 5. Arrays

- Fixed-size objects on the heap; `arr.length` is a `final` field (not a method!).
- Arrays are **covariant** (`String[]` is a subtype of `Object[]`), which can trigger `ArrayStoreException` at runtime:
  ```java
  Object[] objs = new String[2];
  objs[0] = 42; // Compiles, throws ArrayStoreException at runtime!
  ```
  This is a major reason generics are *invariant* (see Module 03).
- Utility methods: `Arrays.copyOf`, `Arrays.equals` vs `Arrays.deepEquals`, `Arrays.sort`, `Arrays.binarySearch` (array must be sorted first!).

---

## 6. Control Flow & Switch Expressions

Modern `switch` expressions (Java 14+) eliminate fall-through bugs and enforce exhaustiveness:

```java
String tier = switch (score / 10) {
    case 10, 9 -> "A";
    case 8     -> "B";
    case 7     -> {
        log("Borderline score: " + score);
        yield "C"; // yield returns a value from a block
    }
    default    -> "F";
};
```

- Labeled `break` / `continue` work for nested loops (`outer: for (...) { break outer; }`).
- In classic `switch` statements, forgetting `break` causes silent fall-through — prefer arrow (`->`) syntax everywhere.

---

## Checkpoint Exercises

1. Write a binary search that cannot overflow even for an array near `Integer.MAX_VALUE`.
2. Predict the output of `String a = "he" + "llo"; String b = "he"; String c = b + "llo"; System.out.println(a == "hello"); System.out.println(a == c);` and explain why (compile-time constant folding vs runtime concatenation).
3. Why does `new BigDecimal("1.0").equals(new BigDecimal("1.00"))` return `false`, while `compareTo` returns `0`?
4. Count actual Unicode characters vs `length()` in `"Hi 🚀!"`.

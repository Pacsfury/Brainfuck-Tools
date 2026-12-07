# Brainf**k Tools
---

## What does BF Tools provide?

BF Tools provides basic tools needed for BF coding and debugging. Right now, it contains:

* **A BF interpreter** to directly execute your BF files
* **Two transpilers**:
  * **To C++** to run your BF files in C++ code
  * **To Python** to run your BF files in Python code

## How to execute

### Interpret code

To run your BF code, use this syntax: (_replace `bftools` with the executable_)
```bash
bftools run file.bf
```

### Transpile code

To transpile your BF code, use this syntax: (_replace `bftools` with the executable_)
```bash
bftools to file.bf lang
```

`lang` can be `python` or `cpp`

## Optimizations Example

When transpiling code like `+++++++[>+++++++<-]`, **BF Tools** doesn't just do a literal translation. It optimizes the output automatically.

**Generated Python Output:**
```python
import sys

memory = [0] * 30000
ptr = 0

memory[ptr] = (memory[ptr] + 7) & 255
while memory[ptr] != 0:
    ptr += 1
    memory[ptr] = (memory[ptr] + 7) & 255
    ptr -= 1
    memory[ptr] = (memory[ptr] - 1) & 255
```

It also recognizes some patterns:
* **[-]**: Puts the actual cell to 0

---

## Future recognizable patterns

* **`[->+++++<]`** ->
```python
memory[ptr + 1] += memory[ptr] * 5
memory[ptr] = 0
```

* **`[->+>+<<]>>[-<<+>>]<`** ->
```python
memory[ptr + 1] = memory[ptr]
```

* **`[->+<]`** ->
```python
memory[ptr + 1] += memory[ptr]
memory[ptr] = 0
```

* **`>[-]<`** ->
```python
memory[ptr + 1] = 0
```

* **`[>]`** ->
```python
while memory[ptr] != 0:
    ptr += 1
```

* **`[<]`** ->
```python
while memory[ptr] != 0:
    ptr -= 1
```

* **`>+++++++<`** ->
```python
memory[ptr + 1] = (memory[ptr + 1] + 7) & 255
```

* **`>-[<+>-]<`** ->
```python
memory[ptr] += memory[ptr + 1]
memory[ptr + 1] = 0
```

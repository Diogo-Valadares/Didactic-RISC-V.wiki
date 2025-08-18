# The Arithmetic and Logic Unit

The Arithmetic and Logic Unit (ALU) is essentially the calculator of the processor. It is responsible for executing the various mathematical operations defined in the ISA. An ALU can operate in different ways depending on the architecture, but in **DRISC-V**, we can think of it as performing a simple two-operand mathematical operation:

### `Source1 Operation Source2 = Result with CNZV`

Where:

- **`Source1`** can be either the value from the **A Bus** or from the **Current PC**  
- **`Source2`** can be either the value from the **B Bus** or the **Immediate Bus**  
- **`Operation`** represents a set of mathematical operations like `+`, `-`, `*`, `>>`, etc., encoded in **5 bits**  
- **`Result`** is directed to the **C Bus** to be written back to the **Register File**  
- **`CNZV`** are 4 bits used to calculate comparisons for branch operations and are directed to the **Operation Controller**.  
  - `CNZV` stands for:
    - **C**arry out  
    - **N**egative  
    - **Z**ero  
    - O**v**erflow

---

The following figure shows the ALU component in the **Logisim simulation**. Note that the inputs for the **A Bus** and **C Bus** are labeled **Source 1** and **Source 2**, and that there are two extra control signals to select the **Program Counter** and the **Immediate Value**:
<p align="center">
  <img src="https://github.com/user-attachments/assets/683f575a-37c0-4a91-877e-9b7665346ba9" alt="ALU Component in Logisim">
</p>
The following table Shows the available operations of the ALU:
The following table shows the available operations of the ALU:

| Encoding | Operation Symbol | Notes                                                                 | Example                          |
|----------|------------------|-----------------------------------------------------------------------|----------------------------------|
| 0        | `+`              | Addition with carry-out stored in `cnzv[0]`                           | `5 + 3 = 8`                      |
| 1        | `<<`             | Logical left shift, equivalent to unsigned multiply by 2             | `5 << 1 = 10`                    |
| 2        | `<`              | Signed less-than comparison (returns 1 if true, else 0)              | `-2 < 3 → 1`                     |
| 3        | `<U`             | Unsigned less-than comparison (returns 1 if true, else 0)            | `250 < 300 → 1`                 |
| 4        | `^`              | Bitwise XOR                                                          | `0101₂ ^ 0011₂ = 0110₂`       |
| 5        | `>>`             | Logical right shift                                                  | `1000₂ >> 2 = 0010₂`           |
| 6        | `\|`             | Bitwise OR                                                           | `0101₂ \| 0010₂ = 0111₂`       |
| 7        | `&`              | Bitwise AND                                                          | `0101₂ & 0011₂ = 0001₂`       |
| 8        | `*`              | 32-bit multiplication (lower 32 bits of result)                      | `6 * 7 = 42`                     |
| 9        | `*H`             | Signed multiplication, returns upper 32 bits                         | `100000 * 100000 → High bits`   |
| 10       | `*HSU`           | Signed × Unsigned multiplication, returns upper 32 bits              | `-1 * 2^31 → High bits`         |
| 11       | `*HU`            | Unsigned multiplication, returns upper 32 bits                       | `2^31 * 2^31 → High bits`       |
| 16       | `-`              | Subtraction with carry-out stored in `cnzv[0]`, used for comparisons | `10 - 3 = 7`                     |
| 21       | `>>>`            | Arithmetic (signed) right shift, equivalent to dividing by 2         | `-8 >>> 1 = -4`                 |
| default  | `0`              | Default case, result is zero                                        | `Invalid op → 0`                |

> **Note**: DRISC-V, like most modern architectures, uses the [two's complement](https://www.geeksforgeeks.org/digital-logic/twos-complement/) number system for signed numbers (i.e., numbers that can go below 0).  
>  
> When you see an operation labeled "unsigned," it means the number is treated as if the highest bit does **not** represent the sign.  
>  
> For example, in the `<U` operation, testing whether `-1 < 0` would result in **false**, because when treated as unsigned, the number `-1` (`0xffffffff`) becomes `4,294,967,295`, which is greater than `0`.

According to the RISC-V Specification, part of the immediate value is used to encode the `>>>` (arithmetic right shift) operation.  
  
This is because shifting more than 32 bits on a 32-bit value results in either `0` or `0xFFFFFFFF`, depending on the sign. Therefore, only **5 bits** are needed from the immediate value to specify the shift amount.  
  
The `OP-IMM` instruction format provides only **3 bits** to select the operation, which are already used for other instructions. To accommodate the `SRAI` (Shift Right Arithmetic Immediate) instruction, **extra bits** from the immediate field are repurposed.  
  
However, the limited 3-bit operation selector prevents **multiplication** and **subtraction** from being supported directly in immediate form.  There is a workaround for subtraction: you can use a **negative immediate** with the `ADDI` instruction to effectively perform subtraction.

# Inside the ALU

![Inside the ALU](https://github.com/user-attachments/assets/69f661e2-db17-4284-8c98-4a9d48d32cce)

We can divide the ALU operation into three parts:

### 1. Source Selection

This is where the operands are chosen. There is also a small circuit for the operation selection, which is responsible for **ignoring the most significant 2 bits in immediate operations that are not Shift Arithmetic**, preventing immediate values from affecting the current operation.

### 2. Result Calculation

All operations receive the same inputs and are calculated **simultaneously**.  
Note that the **adder/subtractor** and the **multiplier** receive operation bits that allow their behavior to be modified. This enables **reutilization of circuits**, minimizing the number of required components.

<p align="center">
  <img src="https://github.com/user-attachments/assets/08ca6ebc-19e3-407f-b8ba-b0216a78e0fc" alt="Inside the Adder and Multiplier" width="500"/>
</p>


### 3. Operation Selection and CNZV Calculation

The selection is done using **two multiplexers**:
- The first is **1-bit wide** and selects between standard operations and the **arithmetic right shift (`>>>`)**.
- The second is **4-bit wide** and selects the final result from all computed operations.

The **CNZV** value is only truly valid for **subtraction operations**(and only used for with subration operations), but it can still return values for other operations, even if they are not meaningful in context.
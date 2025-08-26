[[Português](./dispositivo-de-tempo-real)]
> [[**← Previous Page**](./User-Input#the-random-number-generator) | [**Next Page →**](./screen)]
# The Real-Time Device

The Real-Time Device (RTD) is a memory-mapped component responsible for storing the value of the `time` CSR and generating the Timer Interrupt signal.

<p align="center">
  <img width="350" alt="image" src="https://github.com/user-attachments/assets/5e7de411-4589-4b18-9c16-84689d26f446" />
</p>

The RTD contains two 64-bit registers. One, called `mtime`, keeps track of the current time, while the other, `mcmptime`, defines the time threshold that triggers a Timer Interrupt signal.

Each 64-bit register is split into two 32-bit segments. These segments can be written using store instructions at the appropriate addresses, and similarly read using load instructions. However, when a CSR read instruction is executed to access the `time` or `timeh` CSRs, a system load instruction automatically retrieves the value from these registers.

# Inside the Real-Time Device

Due to limitations in the Logisim simulation, the RTD register cannot update faster than the processor's clock. To work around this, a pulse generator was created and connected to the clock input of the `mtime` counter, allowing it to update twice per clock cycle.

Although the full value is 64 bits, each register is divided into two 32-bit segments. This design simplifies the circuitry required for data exchange.

<p align="center">
  <img width="800" alt="image" src="https://github.com/user-attachments/assets/6c0cc3aa-52ad-4ff8-8bac-d15de6a828b7" />
</p>

This component was created following the [RISC-V Advanced Core Local Interruptor Specification](https://github.com/riscvarchive/riscv-aclint)

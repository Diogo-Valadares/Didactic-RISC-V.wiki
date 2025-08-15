# 🖥️ The DRISC-V Architecture

This chapter provides detailed information about the implementation of the **DRISC-V architecture**. Some technical aspects may not be fully described here and are instead referenced in the [RISC-V Ratified ISA Specification](https://lf-riscv.atlassian.net/wiki/spaces/HOME/pages/16154769/RISC-V+Technical+Specifications#ISA-Specifications).

This documentation focuses on how specific components of the architecture have been implemented and how they interact with the I/O devices developed for this project.

---

## 📑 Summary

### [1. Overview](./architecture-overview)

#### [1.1 Introduction](./architecture-introduction)  
> General context and goals of the DRISC-V design.

#### [1.2 RISC-V Implementation](./risc-v-implementation)

##### [1.2.1 Available Instruction Set](./available-instruction-set)  
> Instructions supported from the RISC-V specification.

##### [1.2.2 Available Non-ISA Features](./available-non-isa-features)  
> Additional architectural features not ISA Related.

### [2. Main Internal Components](./main-internal-components)

#### [2.1 ALU](./alu)  
> Performs mathematical operations.

#### [2.2 Register File](./register-file)  
> The internal memory of the processor.

#### [2.3 Program Counter](./program-counter)  
> A special register that keeps track of the current instruction address.

#### [2.4 Input Buffer](./input-buffer)  
> Handles incoming data from Input and Output devices.

#### [2.5 RAM](./ram)  
> Stores data and instructions for the processor.

#### [2.6 Operation Controller](./operation-controller)  
> Coordinates control signals and instruction decoding.

#### [2.7 CSR Controller](./csr-controller)  
> Manages special purpose registers.

### [3. I/O Devices](./io-devices)

#### [3.1 Input Devices](./input-devices)

##### [3.1.1 Keyboard](./keyboard)  
> Provides typing input.

##### [3.1.2 Switches and Joystick](./switches-and-joystick)  
> Provides binary and directional input.

##### [3.1.3 Random Number Generator](./random-number-generator)  
> Provides pseudo-random values.

##### [3.1.4 Real-Time Device](./real-time-device)  
> Provides time-based data for scheduling or delays.

#### [3.2 Output Devices](./output-devices)

##### [3.2.1 Screen](./screen)  
> Displays graphical output.

##### [3.2.2 Terminal](./terminal)  
> Displays text information.

##### [3.2.3 Software Interrupt Register](./software-interrupt-register)  
> Triggers software-based interrupts for control flow.
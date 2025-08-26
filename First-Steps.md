[[Português](./Primeiros-Passos)]
> [[**← Previous Page**](./the-simulation) | [**Next Page →**](./running-the-simulation)]
# First Steps

Before running the simulation, a few tools are required. This isn't a precise step-by-step guide, but it provides all the information you need to get started.

---

## 🖥️ Visual Simulation (Logisim Evolution)

If you just want to explore the visual simulation, you'll need:

- [Java 21](https://www.oracle.com/java/technologies/downloads/#java21) — required to run the simulator  
- [Logisim Evolution](https://github.com/logisim-evolution/logisim-evolution/releases/) — preferably the latest version

After installing Java and downloading the `.jar` file for Logisim Evolution, you can open it directly. To load the simulation file, go to `File > Open` and select either `drisc.circ` or `drisc_with_no_csr.circ` located at the root of this repository.

---

## ⚙️ SystemVerilog Simulation

To run the SystemVerilog simulation, you'll need:

- [Icarus Verilog](https://bleyer.org/icarus/) — the recommended simulator (others may work but could lack full compatibility)  
- [Visual Studio Code](https://code.visualstudio.com/) — for editing and running the simulation via its internal terminal  
  _(Note: Running the simulation directly through the Windows terminal may not display colors correctly)_

### 🔍 Recommended Tools for SV Simulation

- [VaporView](https://marketplace.visualstudio.com/items?itemName=lramseyer.vaporview) — VS Code extension for inspecting waveform output  
- [SystemVerilog - Language Support](https://marketplace.visualstudio.com/items?itemName=eirikpre.systemverilog) — syntax highlighting for SystemVerilog  
- [.NET Framework](https://dotnet.microsoft.com/pt-br/download) — required if you prefer using the lightweight executable instead of the full SV interface  
- ⚠️ The simulation may run on Linux, but some features are not guaranteed to work

Once everything is installed, open the `verilog` folder in Visual Studio Code by going to `File > Open Folder`, selecting the folder, and choosing to trust its authors.

---

## 🧾 Writing Assembly Programs

For writing assembly code for the simulations, it's recommended to use [Notepad++](https://notepad-plus-plus.org/downloads/), as this repository includes syntax highlighting support.

To install the custom language definition in Notepad++:

1. Go to `Language > User Defined Language > Define Your Language`
2. In the window that appears, click `Import`
3. Select the file `DRISC_Notepad++_Syntax_Hilight.xml` located at the root of this repository
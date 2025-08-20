> [[**← Previous Page**](./Real-Time-Device) | [**Next Page →**](./terminal)]
# The Screen

The Screen is a component that allows graphics to be rendered by the processor. It operates in a simplified manner compared to real screens, where each pixel is mapped to an address in memory. This design allows you to change the color of any pixel using a single store instruction.

The screen has a square aspect ratio, with a resolution that can be configured to any power-of-two value below 256. For practical reasons, the default resolution is set to 64, using 14 bits to address every pixel (6-bit word addresses for each axis).

Since each pixel requires at least 24 bits to represent its color, each one is mapped to a full 32-bit word. Therefore, to move from one pixel to the next, you must increment or decrement the address by 4.

Although the screen is available in Logisim, due to the limited performance of the simulation, it is recommended to use the SystemVerilog simulation for more complex rendering tasks.

<p align="center">
  <img width="500" alt="image" src="https://github.com/user-attachments/assets/cff4ecc1-7806-4776-afff-f2698591ea41" />
</p>

In the SystemVerilog interface, there are two important configuration options. The first is the resolution, which can be adjusted as needed. The second is the Screen Refresh Delay, which controls how frequently the program reads the file—lower values result in faster refresh rates.

<p align="center">
  <img width="628" height="557" alt="image" src="https://github.com/user-attachments/assets/a5c9b791-ae44-417a-b6e8-9ad370ef3367" />
</p>

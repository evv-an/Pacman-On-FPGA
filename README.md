# Pac-Man on FPGA

A two-level Pac-Man game built in Verilog on a DE1-SoC FPGA board, played on a VGA monitor in portrait. Final project for ECE 287 (Digital Systems Design), Miami University, Fall 2026.

## Features

- Two levels with different mazes
- Four ghosts, each with its own chase behavior
- Power pellets, scoring, lives, and win and game-over screens
- Push button or joystick controls
- A hidden easter egg on each level

## Running It

Compile `vga_driver_to_frame_buf.qpf` in Quartus Prime Lite 23.1 (or use the `.sof` from the latest release), program the DE1-SoC, and flip SW9 on to start.

## Team

Evan Sabol and Ash Carr

## Credits

VGA and frame buffer starter code by Dr. Peter Jamieson. AI tool usage is listed on the wiki's Citations page.

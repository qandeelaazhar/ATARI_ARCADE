# Atari Breakout – 8086 Assembly
A low-level implementation of the classic Atari Breakout arcade game developed entirely in 8086 Assembly Language. The project demonstrates direct interaction with hardware and system services through BIOS and DOS interrupts, combining graphics rendering, input processing, collision detection, and sound generation within a real-mode DOS environment.

## Features:
Direct screen rendering using video memory (0xB800)
Real-time keyboard input handling via BIOS interrupts
Ball physics with wall, paddle, and brick collision detection
Dynamic score and life management system
PC speaker sound effects for gameplay events
Multi-row brick layout with win/lose conditions
Welcome screen and in-game user interface

## Technologies:
8086 Assembly Language
NASM Assembler
BIOS Interrupts (INT 10h, INT 16h)
DOS Interrupts (INT 21h)
PC Speaker & Programmable Interval Timer (PIT)
DOSBox for execution and testing
Controls
Key	Function
Enter	Start Game
←	Move Paddle Left
→	Move Paddle Right
Esc	Exit Game

## Objective:

Control the paddle to keep the ball in play, destroy all bricks, maximize your score, and clear the board before running out of lives.

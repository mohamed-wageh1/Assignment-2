
Operating Systems – Assignment 2

Student: Mohamed Wageh
ID: 24100445
Course: CSE233 – Operating Systems

About the Project

This project covers basic process management and the role of the linker and loader in Linux.

It contains C programs demonstrating process creation using fork(), linking multiple C files, and inspecting dynamic libraries.

Exercises

Exercise 1 – Process Creation

Demonstrates how to create a child process using the fork() system call and distinguish between parent and child processes.

Exercise 5 – Role of the Linker

Demonstrates how the linker combines two separate C files and connects function calls between them.

Exercise 6 – Role of the Loader

Demonstrates a simple C program and uses ldd to inspect its dynamic library dependencies.

Project Structure

File

Description

fork.c

Process creation using fork()

file1.c

Contains the hello() function

file2.c

Calls the hello() function

simple_program.c

Simple program for inspecting shared libraries

Makefile

Automates compilation

answers.txt

Assignment answers and explanations

LICENSE

MIT License

Requirements

Linux operating system

GCC compiler

GNU Make

Install the required tools on Ubuntu:

sudo apt update
sudo apt install gcc make

Note: The fork() system call requires a Unix-like environment. Run this project using Linux or WSL.

Compilation

Compile all programs using:

make

Running the Programs

Run the process creation example:

./fork

Run the linker example:

./output_program

Run the simple program:

./simple_program

Checking Dynamic Libraries

Use ldd to inspect the shared libraries required by the simple program:

ldd simple_program

Cleaning

Remove the compiled executables:

make clean

License

This project is licensed under the MIT License.
=======
# Assignment-2
85119dba27c34fda499483c175e02b704e61ab13

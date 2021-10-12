The project is written in C89 (as its name implies) and NASM. This is done to accommodate for compiler choices.

## CMake
CMake provides one of the best ways to generate a specific project file. Compilation under specific compilers can be easily tested with CMake, provided that the compiler is installed. What also makes CMake effective is that it also liberates the user of having to install an entire IDE. If the standard build tools (e.g. Visual Studio 2017/2019 build tools) are installed, CMake ensures that the compiler executable is called with the correct parameters. This means that project can be edited with vim or emacs, while CMake handles compilation as a Visual Studio 2019 DLL file.

## C Compiler
The project has been tested to compile using the following compilers:
- Visual C++ 6.0
- Visual Studio 2008/2010/2012/2013/2015/2017/2019
- MinGW (under Linux cross-compile targeting Win32)

## x86 Assembler
Netwide Assembler (NASM) is specifically chosen because it is a standalone assembler. The directives are very straightforward, and very few are required to write a working program. NASM works very well when combined with CMake, as there is practically no configuration required to assemble code.

Microsoft Macro Assembler (MASM) is specific to Visual Studio and is difficult to read for beginners, especially with the number of macros required to assemble a basic program. Meanwhile, GNU Assembler (GAS) is specific to GCC/MinGW, but is easier to read (in Intel dialect mode). NASM gets the best of both assemblers by being usable in both Visual Studio and MinGW, while the syntax is very readable.

## Visual C++ 6.0
Visual C++ 6.0 (VC6) is an outlier to all of this. It is not supported by CMake, and is a compiler from 1998. It also doesn't properly compile all conformant C++98 code. What it lacks in these areas is made up for in compatibility and period-accuracy. Programs compiled with VC6 are able to run under Windows 95, Windows 98, Windows NT 4.0, Windows 2000, Windows XP, and above. Diablo II was compiled with VC6, and reverse-engineering efforts back up this claim. If VC6 is to be the desired build target, development does not necessarily need to be done with VC6. Another tool may be used to develop the project, while VC6 is used to compile the release build.

The VC6 project takes bit more work than CMake to configure. Every ASM file in the project will need to copy and paste custom compile settings taken from an ASM file already included with the project. The VC6 project has also been configured to depend on [libunicows](http://libunicows.sourceforge.net/). This is added to lessen the headache of dealing with Windows A and W functions by taking away the one practical reason why one would ever choose the A functions. It is highly recommended to download the static library and add the folder containing the static library to Windows's PATH environment variable.

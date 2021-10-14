A call patch is a code edit patch that allows for the execution of custom defined code. A call can be made to a function that is a complete reimplementation of the original code, an extension of the original code, or an entirely new function that entirely changes the way the game behaves.

What makes a call patch even more effective than a standard byte patch is the ability to write nearly all of the redirected code in standard C. The call patch is so effective and versatile, that it forms the backbone of many code edit mods. The main disadvantage for beginners is its steep learning curve. The most significant barrier to creating call patches is heavy dependency on assembly knowledge and reverse engineering ability.

While there are multiple ways to write the assembly portion correctly, the best techniques tend to be the option that depends the least on assembly. Remember that the point of a call patch is to take advantage of custom code written in C, while using assembly to act as the shim layer between the original code and the new code. If the assembly code starts expanding to include access to data structures, multiple conditional logic, multiple function calls, global variable access, or the use of [assembly opcodes that are not beginner-friendly](https://www.fermimn.edu.it/linux/quarta/x86/stos.htm), consider whether that functionality could have been written entirely in C. It may even be more optimal to shift a patch or expand its range in order to write less assembly.

In very much the same way, the C code should be completely devoid of any assembly code. There should not be any direct use of inline assembly from that point.

# Example: Hello World!
In this example, we will spawn a pop up message containing the text "Hello world!" when we select a character and create a game in Diablo II.

Note that the game version being used to demonstrate this functionality is 1.10. Although the addresses will be different, this should work for all versions of the game supported by D2Template89.

## Finding the Game Creation Code
It isn't immediately obvious where to place the patch, but we could try to set a breakpoint on a particular function, and then step over the code to find the game loop. The game loop will be an infinitely repeating loop that only ends when the "Save and Exit" option is selected in the Game Menu.

We will first want to select a character and create a single player game. Since we just want to find the topmost layer of the game loop, we will want to set a breakpoint on any code that is executed during the game loop. One notable example would be the mouse cursor position being updated every time the game loop is executed. So let's find the cursor's x-position.

Since we cannot know the exact value of the cursor's x-position, we can get a pretty good approximation after 8 scans using the "Smaller/Lesser than" and "Bigger/Greater than" options. Before you scan, you will want to move the mouse either to the left half or the right half of the screen, respectively. Make sure that you are scanning for a value equal to half the game's window width. That will be 320 in 640x480 mode, and 400 in 800x600 mode.

[[Call_Patch_Example/Scan_Smaller.PNG]]
[[Call_Patch_Example/Scan_Bigger.PNG]]

The variable we are looking for should be something that changes only when the mouse moves, and must not fluctuate to unexpected values. My advice is to have the game window open at the same time you have line-of-sight to the scan table, so you can move the game cursor to update the values. Once you have found the correct variable, add its address to the address table. If you cannot find the variable, retry the steps above.

[[Call_Patch_Example/Mouse_Cursor_X.PNG]]

Next, we will want to find out what code is responsible for modifying the variable. Remember that we are doing this simply to find an appropriate address to set a breakpoint.

[[Call_Patch_Example/Mouse_Cursor_X_FindWrites.PNG]]

Move the cursor around to log writes to the cursor's position-x.

[[Call_Patch_Example/Mouse_Cursor_X_Writes.PNG]]

Once we jump to the correct point in the game code, we will want to set a breakpoint somewhere near the `mov`. Next, move your mouse into the game window. This should trigger the breakpoint. Disable the breakpoint before continuing. Next, you will want to find the keyboard shortcut for your debugger's Step Over functionality. Do not press the Step Into or Step Out option. Hold down the keyboard shortcut until you notice that the game is noticeably looping over the same lines of code. If the debugger leaves debugger tracing after the first Step Over, try to set the breakpoint at a different nearby starting place.

[[Call_Patch_Example/Debug_Start.PNG]]

If everything is done correctly, you will notice that the loop constantly jumps to an address at D2Client.dll, offset 0x25E6.

[[Call_Patch_Example/Debug_End.PNG]]

If you scroll down, you will find the return opcodes that are called when the game exits. Before you apply the next steps, make sure you are in a game. What you will need to do is set breakpoints on both `ret` opcodes. Since we don't know which of the two are responsible for leaving the function, we will want to have both ready. You can now safely leave debug stepping now by selecting the debugger's Run option.

[[Call_Patch_Example/Debug2_Start.PNG]]

Next, Save and Exit the game. The breakpoint should have been triggered, and we will just Step Over once. We will find our debugger in the function responsible for calling the function that contains the game loop. Ideally, we would also want to test that this function is not triggered by any other circumstances. To do so, you would set a breakpoint at a position prior to the game loop function call, and perform various actions that may potentially trigger the breakpoint. However, since we are running 1.10, we can see the game is logging the game creation before the game loop function is called. This should be conclusive proof that this is indeed the target patch area.

[[Call_Patch_Example/Debug2_End.PNG]]

## Patch Location
The next step is to figure out where we would like to patch. It may be difficult for a beginner to figure out where to patch, but there are some patterns that can be used to figure out where to start.

The first thing we need to acknowledge is that our patches require a minimum of 5 bytes. The reason for this is that our call opcode is 1 byte, while a relative function offset is 4 bytes in x86. This requirement, in conjunction with the next points, can make finding a suitable patch location difficult.

Next, we need to look for an area that heavily utilizes registers while also involving the least amount of absolute addressing. Absolute addressing is when instructions directly access, modify, or execute something at a fixed location in memory. An example of this is `mov dword [D2Client.dll+0x7452], eax`. In x86, register manipulations tend to be quicker to replicate than manipulations that include absolute addressing. Manipulations involving absolute addresses require an entire hierarchy of definitions, which can be an annoyance for trivial variables or functions. However, they may be required if given no other option, or if the manipulation of that variable or portion of code is the intended goal.

Because our patch overrides portions of the code, we need to ensure that the state of the game matches with the expectations of the code that surrounds our patch. This means that registers and variables in memory need to match assumptions, unless they are the target of our patch. In our case, we don't want to involve any variables or registers. Therefore, we also want to avoid patching on code that involves absolute addressing.

Finally, if we choose a spot that contains `push` or `call` opcodes, we will want to make sure that the expected state of the stack and registers are preserved before we return from our shim. Manipulation of the stack in this case can be tricky, but is possible.

Take some time to look at the above screenshots and see if you can notice some patterns. When you are finished, see below for the color-annotated version of the same code.

[[Call_Patch_Example/Debug2_End_Patch_Spots.PNG]]

In this screenshot, the code annotated in black is completely unusable. While it may be suitable for adding patches, it is executed only after the game loop is finished. In other words, if we were to patch the area in black, our "Hello world!" message will only appear after "Save and Exit" is selected. The code annotated in red is technically usable, but not very quick to deal with. This is due to the usage of absolute addressing. If we were to patch this area, we would need to add new function and variable definitions just to reimplement the functionality of that code. Lastly, the blue area is suitable for quickly patching and dealing with the replacement code.

Take some time to look at the above screenshots and answer the following questions:

- Which DLL contains the code that we want to replace?
- Where in the DLL do we want to start applying our patch?
- Where in the DLL do we want our patch to stop?

## Writing the Patch
Hopefully, you've figured out the answers before arriving at this point. Since GitHub does not have official support for spoiler tags, the answers will be written at the end of this section. To write our patch, we will want to go to `src/patches.c`.

```C
#include "patches.h"

#include "patch.h"

static struct Patch patches[] = {
  {0},
};
```

Here, we want to apply our patches. We will need to apply the answer to the first question.

```C
#include "patches.h"

#include "patch.h"

static struct Patch patches[] = {
  { D2Dll_kD2Client, },
  { D2Dll_kD2Client, },
  { D2Dll_kD2Client, },
};
```

Next, we will need the answer to the second question.

```C
#include "patches.h"

#include "patch.h"

static struct Patch patches[] = {
  { D2Dll_kD2Client, 0xB4F7, },
  { D2Dll_kD2Client, 0xB4F7, },
  { D2Dll_kD2Client, 0xB4F7 + 1, },
};
```

Next, we will need to use `kPatchNop` and `kPatchCall` from `src/patch_const.h` to help us apply a call patch. We use the NOP patch to clear the area for patching, and the call byte to start a call patch. In addition, we need to declare a shim that will act as the intermediate layer between our custom function and the original Diablo II code. We will define the shim later.

```C
/* In src/hello_world.h */
extern void PopUpHelloWorld_Shim(void);

/* In src/patches.c */
#include "patches.h"

#include "hello_world.h"
#include "patch.h"
#include "patch_const.h"

static struct Patch patches[] = {
  { D2Dll_kD2Client, 0xB4F7, kPatchNop, },
  { D2Dll_kD2Client, 0xB4F7, kPatchCall, },
  { D2Dll_kD2Client, 0xB4F7 + 1, &PopUpHelloWorld_Shim, },
};
```

Next, we will need to specify that the NOP patch and call byte are not relative, but the function pointer is relative. Since this is C89, we do not have access to `bool`, `true`, nor `false` (I highly do not recommend using `TRUE` or `FALSE` from `windows.h`).

```C
/* In src/hello_world.h */
extern void PopUpHelloWorld_Shim(void);

/* In src/patches.c */
#include "patches.h"

#include "hello_world.h"
#include "patch.h"
#include "patch_const.h"

static struct Patch patches[] = {
  { D2Dll_kD2Client, 0xB4F7, kPatchNop, 0, },
  { D2Dll_kD2Client, 0xB4F7, kPatchCall, 0, },
  { D2Dll_kD2Client, 0xB4F7 + 1, &PopUpHelloWorld_Shim, 1, },
};
```

Finally, we will use a combination of our answers to questions 2 and 3 to specify the patch size. While you could do the math in a hexadecimal calculator, it actually helps more with documentation purposes to perform the math within the code itself. There are no downsides to doing this, as the compiler will optimize the expression down to the correct answer. As a reminder, a call patch must be at least 5 bytes in size. You may notice also that our NOP patch is exactly 5 bytes, and will not have any effect on the program, after the other patches are applied. While this is true, the NOP patch would become necessary when a patch needs to clear out more than 5 bytes in size, so keep that in mind when working with call patches beyond this tutorial.

```C
/* In src/hello_world.h */
extern void PopUpHelloWorld_Shim(void);

/* In src/patches.c */
#include "patches.h"

#include "hello_world.h"
#include "patch.h"
#include "patch_const.h"

static struct Patch patches[] = {
  { D2Dll_kD2Client, 0xB4F7, kPatchNop, 0, 0xB4FC - 0xB4F7 },
  { D2Dll_kD2Client, 0xB4F7, kPatchCall, 0, sizeof(kPatchCall) },
  { D2Dll_kD2Client, 0xB4F7 + 1, &PopUpHelloWorld_Shim, 1, sizeof(&PopUpHelloWorld_Shim) },
};
```

## Payload Implementation
This is the easiest part. We will simply declare a function in `src/hello_world.h`.

```C
#ifndef D2TEMPLATE_HELLO_WORLD_H_
#define D2TEMPLATE_HELLO_WORLD_H_

#ifdef __cplusplus
extern "C" {
#endif /* __cplusplus */

void PopUpHelloWorld(void);
void PopUpHelloWorld_Shim(void);

#ifdef __cplusplus
} /* extern "C" */
#endif /* __cplusplus */

#endif /* D2TEMPLATE_HELLO_WORLD_H_ */
```

And define the function in `src/hello_world.c`.

```C
#include "hello_world.h"

#include <stddef.h>
#include <windows.h>

void PopUpHelloWorld_Shim(void) {
  MessageBoxW(NULL, L"Hello world!", L"Notice", MB_OK);
}
```

## Shim Implementation
Now we will need to implement the shim. In `src/hello_world_shim.asm`, we will implement our shim. Here is the template that we will fill out. Note that in NASM, the semicolon (;) represents the start of a one-line comment.

```ASM
; An underscore is prepended to functions declared __cdecl. Otherwise,
; the default calling convention is used, which is usually __cdecl.
; This is the function we will define in this file.
global _PopUpHelloWorld_Shim

; This allows us to reference PopUpHelloWorld in our ASM code. We
; do not define this function in this file.
extern _PopUpHelloWorld

; These are other sections. They aren't necessary here.
section .data
section .bss

; This is the section where functions should be defined.
section .text

_PopUpHelloWorld_Shim:
    ; Write the shim implementation here
```

I would recommend taking a look at the screenshot containing the code we are looking to replace. Take a look at the code that we have replaced and what we need to replicate. If we make one mistake, the game could crash or behave incorrectly. Spend some time on the implementation of this shim before scrolling down further.

Here is the shim I would use for this patch:

```ASM
; An underscore is prepended to functions declared __cdecl. Otherwise,
; the default calling convention is used, which is usually __cdecl.
; This is the function we will define in this file.
global _PopUpHelloWorld_Shim

; This allows us to reference PopUpHelloWorld in our ASM code. We
; do not define this function in this file.
extern _PopUpHelloWorld

; These are other sections. They aren't necessary here.
section .data
section .bss

; This is the section where functions should be defined.
section .text

_PopUpHelloWorld_Shim:
    ; Replicate what the game should see after the code is executed.
    sub eax, edi
    xchg eax, dword [esp] ; This is used to exchange values.
    push eax
    call ebx

    ; x86 function prologue.
    push ebp
    mov ebp, esp

    ; Before calling the function containing our custom code, we will
    ; first push the 3 caller-saved registers, which will allow us to
    ; restore their original values at a later point.
    push eax
    push ecx
    push edx

    ; Call our function with the custom code.
    call _PopUpHelloWorld

    ; Restore the value of the 3 caller-saved registers. They must be
    ; restored in reverse-order of the pushes.
    pop edx
    pop ecx
    pop eax

    leave
    ret
```

With this, the patch should be ready. Make sure to add the files `src/hello_world.c`, `src/hello_world.h`, and `src/hello_world_shim.asm` to the CMakeLists.txt file. Compile the code, and load the DLL into the game process. While the DLL is loaded, every time a game is created, you should see the "Hello world!" message pop up.

[[Call_Patch_Example/Success.PNG]]

Answers to the above questions:
- Which DLL contains the code that we want to replace? **D2Client.dll**
- Where in the DLL do we want to start applying our patch? **0xB4F7**
- Where in the DLL do we want our patch to stop? **0xB4FC**
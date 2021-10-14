A NOP patch, otherwise known as a no-operation patch, is a code edit patch that disables the functionality of code. They are usually used when the effects of the original code is undesirable, or when new space needs to be "cleared" in order to apply another code edit patch.

## Example: Multibox Patch
Diablo II typically prevents more than one copy of the game from opening. There are multiple ways to disable this check, with the most commonly used being a simple `jmp` operation. This tutorial will instead implement the same functionality using a NOP patch. Note that the game version being used to demonstrate this functionality is 1.10. Although the addresses will be different, this should work for all versions of the game supported by D2Template89.

The first thing we will need is a hint to figure out what to patch.

[[Example---Enabling-Multibox-with-NOP-Patch/multibox_hint.PNG]]

In the picture, you will see the text `Only one copy of Diablo II may run at a time.` in the message box that popped up. We can use this text to help us find the patch address.

[[Example---Enabling-Multibox-with-NOP-Patch/Text_Scan.PNG]]

This will only give us the position where the text is stored. We will need to find out where in the code this text is used.

[[Example---Enabling-Multibox-with-NOP-Patch/Address_Scan.PNG]]

Now that we've found the position where the text is used, we will want to jump to that address.

[[Example---Enabling-Multibox-with-NOP-Patch/Go_to_address.PNG]]
[[Example---Enabling-Multibox-with-NOP-Patch/Go_to_address_02.PNG]]

Scroll up. We can see that there are two branches of code underneath the `je`. We can see that the area covered by the red line is the branch code that contains the usage of the `Only one copy...` text. This means that we do not want to execute this code. We want to instead guarantee that the code in the blue is always executed.

[[Example---Enabling-Multibox-with-NOP-Patch/Target.PNG]]

In our case, we will avoid the red area of code using a NOP patch. You will need to answer the following questions.
- Which DLL contains the code that we want to disable?
- Where in the DLL do we want to start applying our patch? In other words, what is the offset of the starting point for the red area within the DLL?
- Where in the DLL do we want the patch to stop? This should be a position **that we do not want to include** in the patch.

All of the answers can be found by taking a look at the screenshot above.

## Writing the Patch
Hopefully, you've figured out the answers before arriving at this point. Since GitHub does not have official support for spoiler tags, the answers will be written at the end of this section. To write our patch, we will want to go to `src/patches.c`.
```C
static struct Patch patches[] = {
  {0},
};
```

Here, we want to apply our patches. We will need to apply the answer to the first question.
```C
static struct Patch patches[] = {
  { D2Dll_kD2GFX, },
};
```

Next, we will need the answer to the second question.
```C
static struct Patch patches[] = {
  { D2Dll_kD2GFX, 0x446C, },
};
```

Next, we will need to use `kPatchNop` from `src/patch_const.h` to help us apply a NOP patch. Do note that the internal patching core has a special case check for this exact `kPatchNop` variable. Therefore, when we seek to apply a NOP patch, we should take care not to use alternatives or substitutes that appear to have similar functionality.
```C
static struct Patch patches[] = {
  { D2Dll_kD2GFX, 0x446C, kPatchNop, },
};
```

We know that the payload is not a function of any kind. We just want NOP values to be repeated throughout the code marked as the red area. Since this is C89, we do not have access to `bool`, `true`, nor `false` (I highly do not recommend using `TRUE` or `FALSE` from `windows.h`).
```C
static struct Patch patches[] = {
  { D2Dll_kD2GFX, 0x446C, kPatchNop, 0, },
};
```

Finally, we require a combination of the answers to question 2 and 3 to fill in the final part of the patch. While you could do the math in a hexadecimal calculator, it actually helps more with documentation purposes to perform the math within the code itself. There are no downsides to doing this, as the compiler will optimize the expression down to the correct answer.
```C
static struct Patch patches[] = {
  { D2Dll_kD2GFX, 0x446C, kPatchNop, 0, 0x44B5 - 0x446C },
};
```

With this, the patch should be ready. Compile the code, and load the DLL into the game process, at a point prior to the execution of the checking code. If done correctly, the game executable should no longer have any restrictions on game process instances.

So, here are the answers to the questions:
- Which DLL contains the code that we want to disable? **D2GFX.dll**
- Where in the DLL do we want to start applying our patch? In other words, what is the offset of the starting point for the red area within the DLL? **0x446C**
- Where in the DLL do we want the patch to stop? This should be a position **that we do not want to include** in the patch. **0x44B5**
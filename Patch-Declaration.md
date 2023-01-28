Patch declaration under D2Template89 follows the same structure as D2Template. One difference is that the patches are instead declared and defined in `src/patches.c` instead of `src/patches.h`. One will also find that `D2DLL_INVALID` no longer exists. D2Template89 is simply able to figure out the number of patches that are available.

# Patch Structure
```C
struct Patch {
  enum D2Dll dll;
  ptrdiff_t offset;
  const void* data;
  int is_relative;
  size_t data_size;
};
```
Each parameter is described in their own sections.

## DLL
The Diablo II DLL being targeted for patching. The following DLLs are defined in `src/d2_dll.h` as being available for patching.
```C

enum D2Dll {
  D2Dll_kBNClient,
  D2Dll_kD2Client,
  D2Dll_kD2CMP,
  D2Dll_kD2Common,
  D2Dll_kD2DDraw,
  D2Dll_kD2Direct3D,
  D2Dll_kD2GDI,
  D2Dll_kD2GFX,
  D2Dll_kD2Game,
  D2Dll_kD2Glide,
  D2Dll_kD2Lang,
  D2Dll_kD2Launch,
  D2Dll_kD2MCPClient,
  D2Dll_kD2Multi,
  D2Dll_kD2Net,
  D2Dll_kD2Sound,
  D2Dll_kD2Win,
  D2Dll_kFog,
  D2Dll_kStorm,
};
```
Note that `binkw32.dll`, `ijl11.dll`, and `SmackW32.dll` are not available for patching, unlike D2Template. This is because these files are not strictly Blizzard or Diablo II DLLs.

## Offset
The offset is used to determine where within a Diablo II DLL to apply a patch.

## Data
The patch payload. This may be a function pointer or a buffer containing bytes. There are predefined buffers in `src/patch_const.h`, with `kPatchNop` being a special case.

Examples include an array of bytes (ex: `const unsigned char[256]`), function pointer (ex: `const void* (__fastcall *)(void)`), and string literal (ex: `"hello world"` or `"\xC0\x01\xDE\xA0\xBE\xE0"`). Note that string literals are null-terminated, so sizeof operations should be subtracted by 1 if the intention is to not include the null terminator character.

## Is Relative
Determines whether the patch payload should be the supplied pointer, but with relative offset adjustment. The most common use case is for functions.

## Data Size
The size of the patch payload, in bytes. For this, it is advised to use the `sizeof` operator with the data as the input.

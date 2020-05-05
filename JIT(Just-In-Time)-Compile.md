# native interface
Natives are dynamically loaded as `.dll` (on windows) or `.so` (on ubuntu). For example, `print_int` is defined in `rcwtlib.dll` and loaded before VM calls `virtual_execute`.
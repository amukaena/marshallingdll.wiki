Welcome to the marshallingdll wiki!

## marshalling exapmle
|CPP Type|C# Type|
|---|---|
|char x[8]|[MarshalAs(UnmanagedType.ByValTStr, SizeConst = 8)] string x|
|char x[16]|[MarshalAs(UnmanagedType.ByValTStr, SizeConst = 16)] string x|
|char x[18]|[MarshalAs(UnmanagedType.ByValTStr, SizeConst = 18)] string x|
|long x|int x|
|struct structX|[StructLayout(LayoutKind.Sequential, CharSet = CharSet.Ansi)] struct structX|
|void Func(structX* x)|void Func([MarshalAs(UnmanagedType.Struct), In, Out] ref structX x)|
|char* Func()|IntPtr Func()|

### IntPtr to string in C#
```
IntPtr ptr = Func();
string str = Marshal.PtrToStringAnsi(ptr);
Marshal.FreeHGlobal(ptr);
```
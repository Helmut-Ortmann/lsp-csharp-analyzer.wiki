# CQuery Langage Server

I use the [C/C++ CQuery](https://github.com/cquery-project/cquery) language server.


## Tips

See the CQuery Settings in CQuery Settings dialog, Contributions:

![](images/CQuerySettings.png)

Here you find things I stumbled about. If you have experiences or correction don't hesitate to contact me.

I admit, my knowledge about clang, C/C++ is limited.

## Extensions

### Symbol 

- Alias 254
- Macro 255

### Function

- Cquery/Callers Usage of a function
- CQuery/Vars Usage of variables

### clang arguments

It tooks me a while to get a foreign C/C++ workspace running. After a lot of try and error I dentified parameters to start with. The easiest way if you have just a bunch of code is to create a '[.Query](#file-cquery)' file in your workspace root.
I got the parameters from the file '[project.cc](https://github.com/cquery-project/cquery/blob/master/src/project.cc)' and as if by magic CQuery works. If it related to this parameters? Whow knows?

    %clang++
    %C -std=gnu11
    %cpp -std=gnu++14
    -xc
    # possible values see in 
    # - project.cc
    -Wno-unknown-warning-option
    -Wno-portable-include-path
    -Wno-missing-field-initializers
    -Wno-unused-parameter
    -Wno-c++11-narrowing
    -Wno-covered-switch-default
    -Wno-unneeded-internal-declaration
    -Wno-inconsistent-missing-override
    -Wno-undefined-var-template
    -Wno-nonportable-include-path
    -Wno-address-of-packed-member
    -Wno-unused-lambda-capture
    -Wno-user-defined-warnings
    -Wno-enum-compare-switch
    -Wno-tautological-unsigned-zero-compare
    -Wno-null-pointer-arithmetic
    -Wno-tautological-unsigned-enum-zero-compare


## File .CQuery

[.CQuery](https://github.com/cquery-project/cquery/wiki/Getting-started#project-setup) File to put clang parameters into. There are other possibilities (See [clang arguments](#clang-arguments)).

## Reference 

- [C# LSP Implementation](CsharpLsp)
- [CQuery experiences](CQuery)
- [CQuery C/C++ language server](https://github.com/cquery-project/cquery)
- [Feature required/provided)](Feature)
- [Filter](filter)
- [Language Server Protocol](https://microsoft.github.io/language-server-protocol/)
- Menu
  - [Menu File](MenuFile)
  - [Menu Do](MenuDo)
  - [Menu Help](MenuHelp)
- [Microsoft filter syntax description](https://msdn.microsoft.com/en-us/library/system.data.datacolumn.expression%28v=vs.110%29.aspx?f=255&MSPPError=-2147217396).
- [OmniSharp/csharp-language-server-protocol](https://github.com/OmniSharp/csharp-language-server-protocol), the C# implementation of LSP here used
- [Settings](Settings)
- [SQLite database](Database)

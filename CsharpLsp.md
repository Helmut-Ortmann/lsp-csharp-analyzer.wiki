# C# Language Server Protocol

I use the [OmniSharp/csharp-language-server-protocol](https://github.com/OmniSharp/csharp-language-server-protocol) to query [CQuery C/C++ language server](https://github.com/cquery-project/cquery).


## Integration

I copied the [OmniSharp/csharp-language-server-protocol](https://github.com/OmniSharp/csharp-language-server-protocol) Projects into the folder:

- csharp_language-server-protocol

Then I check and integrate the needed changes form:   

- LspAnalyzer\csharp_language-server-protocol\

## Known issues

- Shutdown leads to an exception

## Extensions

All adaptions/changes in the source code of [OmniSharp/csharp-language-server-protocol](https://github.com/OmniSharp/csharp-language-server-protocol) I put into the folder:

- LspAnalyzer\csharp_language-server-protocol\

### List of 

- Symbol Kind 255=Macro
- Function CQuery/Callers

Before getting a new release

## Reference 

- [CQuery experiences](CQuery)
- [CQuery C/C++ language server](https://github.com/cquery-project/cquery)
- [Feature required/provided)](Feature)
- [Filter](filter)
- [Language Server Protocol](https://microsoft.github.io/language-server-protocol/)
- [C# LSP implementation](CsharpLsp)
- Menu
  - [Menu File](MenuFile)
  - [Menu Do](MenuDo)
  - [Menu Help](MenuHelp)
- [Microsoft filter syntax description](https://msdn.microsoft.com/en-us/library/system.data.datacolumn.expression%28v=vs.110%29.aspx?f=255&MSPPError=-2147217396).
- [OmniSharp/csharp-language-server-protocol](https://github.com/OmniSharp/csharp-language-server-protocol), the C# implementation of LSP here used

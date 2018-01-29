# Database

Sometimes it's useful to analyse code. To do this LSP Analyzer can store symbols in an SQLite database.

![](images/SymbolDatabase.png)

## Location

Currently the SQListe database is fix at location:

- c:\temp\DbSymbol.sqlite

## Known restrictions

-  The language server has to support empty symbols to get all available symbols
  -  [OmniSharp/csharp-language-server-protocol](https://github.com/OmniSharp/csharp-language-server-protocol) doesn't allow empty symbols
    -  Fix: 
       - Argument cannot be null, empty, or entirely composed of whitespace: 'query'
       - Comment throw exception in case of empty string (it works)    





## Reference 

- [Client Features explained](https://code.visualstudio.com/docs/extensionAPI/language-support), VS Code
- [CQuery C/C++ language server](https://github.com/cquery-project/cquery)
- [Language Server Protocol](https://microsoft.github.io/language-server-protocol/)
- [Microsoft filter syntax description](https://msdn.microsoft.com/en-us/library/system.data.datacolumn.expression%28v=vs.110%29.aspx?f=255&MSPPError=-2147217396).
- [OmniSharp/csharp-language-server-protocol](https://github.com/OmniSharp/csharp-language-server-protocol), the C# implementation of LSP here used

# Database

Sometimes, it's useful to analyse code. To do this LSP Analyzer can store symbols in an SQLite database.

![](images/SymbolDatabase.png)

## Metrics

- [Do, Code Metrics](MenuDo)

![](images/MenuDoCodeMetrics.png) 

## code_item_kind

The possible code item kinds like

- Enum
- File
- Function
- Macro

## code_items

The code items.

##code_item_usages

The usage of the code items. E.g. Function-Call or Variable usage.


## files

The files the code_items are defined/specified in.

## Location

Currently the SQListe database is fix at location:

- c:\temp\DbSymbol.sqlite

## Dialog

- Create Database

![](images/GenerateSqlDatabase.png)



## Reference 

- [Client Features explained](https://code.visualstudio.com/docs/extensionAPI/language-support), VS Code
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

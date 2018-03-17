# Filter

The responses of the language server are stored in data tables and visiualized in grids. Every type of response has it's own tab to quickly switch between different views.

![](images/LspAnalyzer.png)

To easily find and analyze in response data LSP Analyzer supports filters.

## Rules

LSP Analyzer visualizes the names to use in filters as tooltip in the columns.

-  The filters are case insensitive
-  All filters are combined 'AND'
-  Arbitrary filter
   -   ( myArbitraryFilter )
   -   E.g.: ( Kind = 'Variable' OR Kind 'Function')
-  Standard filter  
   -   Standard filters refer to one grid colums  
   -   Standard filters contains a Wildcard ('*') at the end
   -   You can add a Wildcard ('*' at the beginning of the filter String)
   -   You can precede a 'NOT ' to inverse logic 
   -   Locate a Wildcard only at the beginning 

Examples (not case sensitive):

-  **NOT %GEN**: Not includes a 'GEN' 
-  ***GEN**: Includes a 'GEN' 
-  **GEN**: Starts with 'GEN'
-  **( Kind = 'Variable' OR Kind 'Function')** 

See also [Microsoft filter syntax description](https://msdn.microsoft.com/en-us/library/system.data.datacolumn.expression%28v=vs.110%29.aspx?f=255&MSPPError=-2147217396).

### Typical error

- '*my*String' isn't allowed
   - Wildcards are allowed at the beginning or at the end
   - hoReverse puts the Wildcard always at string end.

### Fields

- Intern
  - The internal reprasentation
- Name
  - The symbol name
- Kind
  - The LSP values according to 'SymbolKind'
  - Function, Variable, File,..   





## Reference 

- [CQuery C/C++ language server](https://github.com/cquery-project/cquery)
- [Language Server Protocol](https://microsoft.github.io/language-server-protocol/)
- [Feature required/provided)](Feature)
- [Filter](filter)
- Menu
  - [Menu File](MenuFile)
  - [Menu Do](MenuDo)
  - [Menu Help](MenuHelp)
- [Microsoft filter syntax description](https://msdn.microsoft.com/en-us/library/system.data.datacolumn.expression%28v=vs.110%29.aspx?f=255&MSPPError=-2147217396).
- [OmniSharp/csharp-language-server-protocol](https://github.com/OmniSharp/csharp-language-server-protocol), the C# implementation of LSP here used
- [Settings](Settings)
- [SQLite database](Database)

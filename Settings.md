# Settings

LSP Analyzer uses a Settings.Json to store settings. It ships with a so called Factory Settings with the default. values

![](images/MenuFile.png)

You have to configure it once and then change only:

- "WorkspaceDirectory"
  - The directory with your source code to analyze 

## Features

- Reset to factory settings
-  Show/Edit Settings.json
-  Show facturary Settings.json


## Config parameters

see file: [Settings.Json](https://github.com/Helmut-Ortmann/lsp-csharp-analyzer/blob/master/LspAnalyzer/Settings.json)

## Storage

- Factary Settings: c:/Program Files (x86)/ho/LSPAnalyzer/Settings.json
- Settings: %APPDATA%/ho/LSPAnalyzer/Settings.Json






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

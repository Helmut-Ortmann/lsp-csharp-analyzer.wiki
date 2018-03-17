# lsp-csharp-analyzer

A windows C# GUI to analyse code with the help of a Language Server. LSP Analyzer is based on the C# Implementation [OmniSharp/csharp-language-server-protocol](https://github.com/OmniSharp/csharp-language-server-protocol). 

![](images/LspAnalyzer.png)

It's possible to store the collected code information in an [SQLite database](Database) and analyze the code according to your needs.


## Goals

- Have a GUI to play with [LSP](https://microsoft.github.io/language-server-protocol/) and language servers
- Get experiences with [LSP](https://microsoft.github.io/language-server-protocol/)
- Analyze language server
- Analyze code
  - Symbols
  - Required Interfaces
  - Provided Interfaces
  - Connect an UML tool with code
  - CQuery/Callers
  - Macros
- Store symbols in an [SQLite database](Database) for analyzing
- Code Metrixs and Code Analyzis

## Features

LSP Analyzer supports the following features:

- [GUI](Gui)
  - Grid
  - [Filter](Filter)
  - Open implementation in Editor
  - Copy names to clipboard 
- Choose language server
- Choose wokspace with code or whatever
  - Capabilities
    - Server
    - Client  
  - Symbol
  - Search gloabl
  - Reference
  - Highlight
  - Hover
  - Additional
    - CQuery/Callers (see where a function is called)
    - CQuery/Vars (see where a variable is used)
    - Macros
    
## First steps

1.  Install and build [CQuery C/C++ language server](https://github.com/cquery-project/cquery)
1.  [Set settings in Settings.Json](Settings.Json) 
3.  Click: Initialize Server
4.  Enter a symbol  (e.g. 'sens' or '*sens' or '%sens')
5.  LSP Analyzer shows you all the matching symbols in the workspace
6.  Select a row and play 

## C# Server Protocol Implementation

- [C# LSP Implementation](CsharpLsp)


## Supported Servers

-  [CQuery C/C++ language server](https://github.com/cquery-project/cquery)
-  Servers with stdio protocol
-  The basic framework [CQuery C/C++ language server](https://github.com/cquery-project/cquery) supports all types

## Feedback

I appreciate feedback and advices!!!

## Reference 

- [C# LSP Implementation](CsharpLsp)
- [Client Features explained](https://code.visualstudio.com/docs/extensionAPI/language-support), VS Code
- [CQuery C/C++ language server](https://github.com/cquery-project/cquery)
- [Feature required/provided)](Feature)
- [Filter](filter)
- [Language Server Protocol](https://microsoft.github.io/language-server-protocol/)
- Menu
  - [Menu File](MenuFile)
  - [Menu Do](MenuDo)
  - [Menu Help](MenuHelp)
- [OmniSharp/csharp-language-server-protocol](https://github.com/OmniSharp/csharp-language-server-protocol), the C# implementation of LSP here used
- [Settings](Settings)
- [SQLite database](Database)


![Screenshot](https://raw.github.com/tgjones/gemini/master/doc/gemini-module-codeeditor.png)

Uses AvalonEdit to provide syntax highlighting and other features for editing C# source files.

#### Provides

* `EditorProvider` for C# source files
* `CodeEditor` control

#### NuGet package

* [Gemini.Modules.CodeEditor](http://nuget.org/packages/Gemini.Modules.CodeEditor/)

#### Dependencies

* [AvalonEdit](https://github.com/icsharpcode/SharpDevelop/wiki/AvalonEdit)

#### Usage

Opening a file with a `.cs` extension will automatically use the `CodeEditor` module to display
the document. You can also use the `CodeEditor` control in your own views:

```xml
<codeeditor:CodeEditor SyntaxHighlighting="C#" />
```
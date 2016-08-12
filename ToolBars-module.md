
![Screenshot](https://raw.github.com/tgjones/gemini/master/doc/gemini-module-toolbars.png)

Adds a toolbar tray to the top of the window. By default, the toolbar tray is hidden - use
`Shell.ToolBars.Visible = true` to show it.

#### NuGet package

* [Gemini](http://nuget.org/packages/GeminiWpf/)

#### Dependencies

* None

#### Usage

First, create commands, as described above in the "Commands" section. Then declare toolbars, toolbar item groups,
and toolbar items. This is how the standard toolbar and toolbar items are declared; you can create your own
toolbars in the same way.

```csharp
internal static class ToolBarDefinitions
{
	[Export]
	public static ToolBarDefinition StandardToolBar = new ToolBarDefinition(0, "Standard");
	
	[Export]
    public static ToolBarItemGroupDefinition StandardOpenSaveToolBarGroup = new ToolBarItemGroupDefinition(
        ToolBars.ToolBarDefinitions.StandardToolBar, 8);
		
	[Export]
    public static ToolBarItemDefinition OpenFileToolBarItem = new CommandToolBarItemDefinition<OpenFileCommandDefinition>(
        StandardOpenSaveToolBarGroup, 0);
}

// ...

Shell.ToolBars.Visible = true;
```

![Screenshot](https://raw.github.com/tgjones/gemini/master/doc/gemini-module-statusbar.png)

Adds a status bar to the bottom of the window.

#### Provides

* `IStatusBar`
* `StatusBarItemViewModel` class

#### NuGet package

* [Gemini](http://nuget.org/packages/GeminiWpf/)

#### Dependencies

* None

#### Usage

```csharp
var statusBar = IoC.Get<IStatusBar>();
statusBar.AddItem("Hello world!", new GridLength(1, GridUnitType.Star));
statusBar.AddItem("Ln 44", new GridLength(100));
statusBar.AddItem("Col 79", new GridLength(100));
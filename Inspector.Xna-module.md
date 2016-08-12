Adds editors for XNA types (`Vector3`, `Color`, etc.) to the Inspector module.

### MonoGame module

Provides a number of utilities and controls for working with MonoGame content in WPF.

#### Provides

* `GraphicsDeviceService` service that implements MonoGame's `IGraphicsDeviceService`
* `DrawingSurface` control that uses `D3DImage` as described
  [here](http://blog.bozalina.com/2010/11/xna-40-and-wpf.html).

#### NuGet package

* [Gemini.Modules.MonoGame](http://nuget.org/packages/Gemini.Modules.MonoGame/)

#### Dependencies

* [MonoGame](http://www.monogame.net)

#### Usage

```csharp
public class MyDrawingSurface : DrawingSurface
{
    protected override RaiseDraw(DrawEventArgs args)
    {
        args.GraphicsDevice.Clear(Color.LightGreen);
        base.RaiseDraw(args);
    }
}
```
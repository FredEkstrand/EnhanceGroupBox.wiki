# GraphicsExtension.RoundedRectanglePath Method 
 

Returns a graphic path of a rounded rectangle with specified parameters.

**Namespace:**&nbsp;<a href="N_Ekstrand_Drawing">Ekstrand.Drawing</a><br />**Assembly:**&nbsp;GroupBox (in GroupBox.dll) Version: 1.0.1.0 (1.0.1.0)

## Syntax

**C#**<br />
``` C#
public static GraphicsPath RoundedRectanglePath(
	this Graphics graphics,
	RectangleF rectangle,
	float radius,
	BorderCorners filter
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function RoundedRectanglePath ( 
	graphics As Graphics,
	rectangle As RectangleF,
	radius As Single,
	filter As BorderCorners
) As GraphicsPath
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static GraphicsPath^ RoundedRectanglePath(
	Graphics^ graphics, 
	RectangleF rectangle, 
	float radius, 
	BorderCorners filter
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member RoundedRectanglePath : 
        graphics : Graphics * 
        rectangle : RectangleF * 
        radius : float32 * 
        filter : BorderCorners -> GraphicsPath 

```

<br />

#### Parameters
&nbsp;<dl><dt>graphics</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ac148eb3" target="_blank">System.Drawing.Graphics</a><br />An encapsulated GDI+ drawing surface instance.</dd><dt>rectangle</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/kwafa1d7" target="_blank">System.Drawing.RectangleF</a><br />A Rectangle structure that represents the boundary to draw.</dd><dt>radius</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">System.Single</a><br />The radius for each corners</dd><dt>filter</dt><dd>Type: <a href="T_Ekstrand_Windows_Forms_BorderCorners">Ekstrand.Windows.Forms.BorderCorners</a><br />The corners to have a radius</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/fbkz3sfb" target="_blank">GraphicsPath</a><br />Returns a GraphicsPath of a rounded rectangle

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/ac148eb3" target="_blank">Graphics</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_Ekstrand_Drawing_GraphicsExtension">GraphicsExtension Class</a><br /><a href="N_Ekstrand_Drawing">Ekstrand.Drawing Namespace</a><br />
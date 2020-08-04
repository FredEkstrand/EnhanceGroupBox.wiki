# GraphicsExtension.FillRoundedRectangle Method (Graphics, LinearGradientBrush, Single, Single, Single, Single, Single, BorderCorners)
 

Fills a rounded rectangle with specified parameters.

**Namespace:**&nbsp;<a href="N_Ekstrand_Drawing">Ekstrand.Drawing</a><br />**Assembly:**&nbsp;GroupBox (in GroupBox.dll) Version: 1.0.1.0 (1.0.1.0)

## Syntax

**C#**<br />
``` C#
public static void FillRoundedRectangle(
	this Graphics graphics,
	LinearGradientBrush brush,
	float x,
	float y,
	float width,
	float height,
	float radius,
	BorderCorners filter
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub FillRoundedRectangle ( 
	graphics As Graphics,
	brush As LinearGradientBrush,
	x As Single,
	y As Single,
	width As Single,
	height As Single,
	radius As Single,
	filter As BorderCorners
)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static void FillRoundedRectangle(
	Graphics^ graphics, 
	LinearGradientBrush^ brush, 
	float x, 
	float y, 
	float width, 
	float height, 
	float radius, 
	BorderCorners filter
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member FillRoundedRectangle : 
        graphics : Graphics * 
        brush : LinearGradientBrush * 
        x : float32 * 
        y : float32 * 
        width : float32 * 
        height : float32 * 
        radius : float32 * 
        filter : BorderCorners -> unit 

```

<br />

#### Parameters
&nbsp;<dl><dt>graphics</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ac148eb3" target="_blank">System.Drawing.Graphics</a><br />An encapsulated GDI+ drawing surface instance.</dd><dt>brush</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/k1x56d3y" target="_blank">System.Drawing.Drawing2D.LinearGradientBrush</a><br />Defines objects used to fill the interiors of graphical shapes such as rectangles, ellipses, pies, polygons, and paths.</dd><dt>x</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">System.Single</a><br />The x-coordinate of the upper-left corner of the rectangle to draw.</dd><dt>y</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">System.Single</a><br />The y-coordinate of the upper-left corner of the rectangle to draw.</dd><dt>width</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">System.Single</a><br />Width of the rectangle to draw.</dd><dt>height</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">System.Single</a><br />Height of the rectangle to draw.</dd><dt>radius</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">System.Single</a><br />The radius for each corners</dd><dt>filter</dt><dd>Type: <a href="T_Ekstrand_Windows_Forms_BorderCorners">Ekstrand.Windows.Forms.BorderCorners</a><br />The corners to have a radius</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/ac148eb3" target="_blank">Graphics</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_Ekstrand_Drawing_GraphicsExtension">GraphicsExtension Class</a><br /><a href="Overload_Ekstrand_Drawing_GraphicsExtension_FillRoundedRectangle">FillRoundedRectangle Overload</a><br /><a href="N_Ekstrand_Drawing">Ekstrand.Drawing Namespace</a><br />
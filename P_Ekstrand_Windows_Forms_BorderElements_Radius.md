# BorderElements.Radius Property 
 

Gets or sets the radius for each corner.

**Namespace:**&nbsp;<a href="N_Ekstrand_Windows_Forms">Ekstrand.Windows.Forms</a><br />**Assembly:**&nbsp;GroupBox (in GroupBox.dll) Version: 1.0.1.0 (1.0.1.0)

## Syntax

**C#**<br />
``` C#
[BrowsableAttribute(true)]
[DefaultValueAttribute(0)]
[DesignerSerializationVisibilityAttribute(DesignerSerializationVisibility.Visible)]
public int Radius { get; set; }
```

**VB**<br />
``` VB
<BrowsableAttribute(true)>
<DefaultValueAttribute(0)>
<DesignerSerializationVisibilityAttribute(DesignerSerializationVisibility.Visible)>
Public Property Radius As Integer
	Get
	Set
```

**C++**<br />
``` C++
public:
[BrowsableAttribute(true)]
[DefaultValueAttribute(0)]
[DesignerSerializationVisibilityAttribute(DesignerSerializationVisibility::Visible)]
virtual property int Radius {
	int get () sealed;
	void set (int value) sealed;
}
```

**F#**<br />
``` F#
[<BrowsableAttribute(true)>]
[<DefaultValueAttribute(0)>]
[<DesignerSerializationVisibilityAttribute(DesignerSerializationVisibility.Visible)>]
abstract Radius : int with get, set
[<BrowsableAttribute(true)>]
[<DefaultValueAttribute(0)>]
[<DesignerSerializationVisibilityAttribute(DesignerSerializationVisibility.Visible)>]
override Radius : int with get, set
```

<br />

#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>

#### Implements
<a href="P_Ekstrand_Windows_Forms_IBorderElements_Radius">IBorderElements.Radius</a><br />

## Remarks
Radius value is restricted to the range of 0 to 10.

## See Also


#### Reference
<a href="T_Ekstrand_Windows_Forms_BorderElements">BorderElements Class</a><br /><a href="N_Ekstrand_Windows_Forms">Ekstrand.Windows.Forms Namespace</a><br />
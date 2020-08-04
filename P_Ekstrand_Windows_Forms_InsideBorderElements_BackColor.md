# InsideBorderElements.BackColor Property 
 

Gets or sets the inside border area color.

**Namespace:**&nbsp;<a href="N_Ekstrand_Windows_Forms">Ekstrand.Windows.Forms</a><br />**Assembly:**&nbsp;GroupBox (in GroupBox.dll) Version: 1.0.1.0 (1.0.1.0)

## Syntax

**C#**<br />
``` C#
[BrowsableAttribute(true)]
[DefaultValueAttribute(typeof(Color), "Control")]
[DesignerSerializationVisibilityAttribute(DesignerSerializationVisibility.Visible)]
public Color BackColor { get; set; }
```

**VB**<br />
``` VB
<BrowsableAttribute(true)>
<DefaultValueAttribute(GetType(Color), "Control")>
<DesignerSerializationVisibilityAttribute(DesignerSerializationVisibility.Visible)>
Public Property BackColor As Color
	Get
	Set
```

**C++**<br />
``` C++
public:
[BrowsableAttribute(true)]
[DefaultValueAttribute(typeof(Color), L"Control")]
[DesignerSerializationVisibilityAttribute(DesignerSerializationVisibility::Visible)]
virtual property Color BackColor {
	Color get () sealed;
	void set (Color value) sealed;
}
```

**F#**<br />
``` F#
[<BrowsableAttribute(true)>]
[<DefaultValueAttribute(typeof(Color), "Control")>]
[<DesignerSerializationVisibilityAttribute(DesignerSerializationVisibility.Visible)>]
abstract BackColor : Color with get, set
[<BrowsableAttribute(true)>]
[<DefaultValueAttribute(typeof(Color), "Control")>]
[<DesignerSerializationVisibilityAttribute(DesignerSerializationVisibility.Visible)>]
override BackColor : Color with get, set
```

<br />

#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/14w97wkc" target="_blank">Color</a>

#### Implements
<a href="P_Ekstrand_Windows_Forms_IInsideBorderElements_BackColor">IInsideBorderElements.BackColor</a><br />

## See Also


#### Reference
<a href="T_Ekstrand_Windows_Forms_InsideBorderElements">InsideBorderElements Class</a><br /><a href="N_Ekstrand_Windows_Forms">Ekstrand.Windows.Forms Namespace</a><br />
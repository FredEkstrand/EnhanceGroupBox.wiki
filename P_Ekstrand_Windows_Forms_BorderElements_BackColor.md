# BorderElements.BackColor Property 
 

In Excitative style the border back color.

**Namespace:**&nbsp;<a href="N_Ekstrand_Windows_Forms">Ekstrand.Windows.Forms</a><br />**Assembly:**&nbsp;GroupBox (in GroupBox.dll) Version: 1.0.1.0 (1.0.1.0)

## Syntax

**C#**<br />
``` C#
[BrowsableAttribute(true)]
[DefaultValueAttribute("SystemColors.Control")]
[DesignerSerializationVisibilityAttribute(DesignerSerializationVisibility.Visible)]
public Color BackColor { get; set; }
```

**VB**<br />
``` VB
<BrowsableAttribute(true)>
<DefaultValueAttribute("SystemColors.Control")>
<DesignerSerializationVisibilityAttribute(DesignerSerializationVisibility.Visible)>
Public Property BackColor As Color
	Get
	Set
```

**C++**<br />
``` C++
public:
[BrowsableAttribute(true)]
[DefaultValueAttribute(L"SystemColors.Control")]
[DesignerSerializationVisibilityAttribute(DesignerSerializationVisibility::Visible)]
virtual property Color BackColor {
	Color get () sealed;
	void set (Color value) sealed;
}
```

**F#**<br />
``` F#
[<BrowsableAttribute(true)>]
[<DefaultValueAttribute("SystemColors.Control")>]
[<DesignerSerializationVisibilityAttribute(DesignerSerializationVisibility.Visible)>]
abstract BackColor : Color with get, set
[<BrowsableAttribute(true)>]
[<DefaultValueAttribute("SystemColors.Control")>]
[<DesignerSerializationVisibilityAttribute(DesignerSerializationVisibility.Visible)>]
override BackColor : Color with get, set
```

<br />

#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/14w97wkc" target="_blank">Color</a>

#### Implements
<a href="P_Ekstrand_Windows_Forms_IBorderElements_BackColor">IBorderElements.BackColor</a><br />

## See Also


#### Reference
<a href="T_Ekstrand_Windows_Forms_BorderElements">BorderElements Class</a><br /><a href="N_Ekstrand_Windows_Forms">Ekstrand.Windows.Forms Namespace</a><br />
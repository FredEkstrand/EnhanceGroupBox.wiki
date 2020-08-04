# GroupBoxRenderer.DrawEnhanceGroupBox Method 
 

Draws a group box control in the specified state and bounds, with the specified group-box, graphics and state.

**Namespace:**&nbsp;<a href="N_Ekstrand_Windows_Forms">Ekstrand.Windows.Forms</a><br />**Assembly:**&nbsp;GroupBox (in GroupBox.dll) Version: 1.0.1.0 (1.0.1.0)

## Syntax

**C#**<br />
``` C#
public static void DrawEnhanceGroupBox(
	IControlElements ce,
	IBorderElements be,
	IHeaderElements he,
	IInsideBorderElements ie,
	bool isDirty,
	EnhanceGroupBoxState state
)
```

**VB**<br />
``` VB
Public Shared Sub DrawEnhanceGroupBox ( 
	ce As IControlElements,
	be As IBorderElements,
	he As IHeaderElements,
	ie As IInsideBorderElements,
	isDirty As Boolean,
	state As EnhanceGroupBoxState
)
```

**C++**<br />
``` C++
public:
static void DrawEnhanceGroupBox(
	IControlElements^ ce, 
	IBorderElements^ be, 
	IHeaderElements^ he, 
	IInsideBorderElements^ ie, 
	bool isDirty, 
	EnhanceGroupBoxState state
)
```

**F#**<br />
``` F#
static member DrawEnhanceGroupBox : 
        ce : IControlElements * 
        be : IBorderElements * 
        he : IHeaderElements * 
        ie : IInsideBorderElements * 
        isDirty : bool * 
        state : EnhanceGroupBoxState -> unit 

```

<br />

#### Parameters
&nbsp;<dl><dt>ce</dt><dd>Type: <a href="T_Ekstrand_Windows_Forms_IControlElements">Ekstrand.Windows.Forms.IControlElements</a><br />IControlElements implementation class used for drawing user defined group box control.</dd><dt>be</dt><dd>Type: <a href="T_Ekstrand_Windows_Forms_IBorderElements">Ekstrand.Windows.Forms.IBorderElements</a><br />IBorderElements implemented class used for drawing user defined boarder elements.</dd><dt>he</dt><dd>Type: <a href="T_Ekstrand_Windows_Forms_IHeaderElements">Ekstrand.Windows.Forms.IHeaderElements</a><br />IHeaderElements implemented class used for drawing user defined header elements.</dd><dt>ie</dt><dd>Type: <a href="T_Ekstrand_Windows_Forms_IInsideBorderElements">Ekstrand.Windows.Forms.IInsideBorderElements</a><br />IInsideBorderElements implemented class used for drawing user defined inside boarder elements.</dd><dt>isDirty</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Boolean value specifies one of the graphical element has changed and control rendering needs updating.</dd><dt>state</dt><dd>Type: <a href="T_Ekstrand_Windows_Forms_EnhanceGroupBoxState">Ekstrand.Windows.Forms.EnhanceGroupBoxState</a><br />One of the EnhanceGroupBoxState values that specifies the visual state of the group box.</dd></dl>

## See Also


#### Reference
<a href="T_Ekstrand_Windows_Forms_GroupBoxRenderer">GroupBoxRenderer Class</a><br /><a href="N_Ekstrand_Windows_Forms">Ekstrand.Windows.Forms Namespace</a><br />
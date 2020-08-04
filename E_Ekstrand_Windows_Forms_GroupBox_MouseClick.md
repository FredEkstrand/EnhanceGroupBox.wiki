# GroupBox.MouseClick Event
 

Occurs when the user clicks the GroupBox control with the mouse.

**Namespace:**&nbsp;<a href="N_Ekstrand_Windows_Forms">Ekstrand.Windows.Forms</a><br />**Assembly:**&nbsp;GroupBox (in GroupBox.dll) Version: 1.0.1.0 (1.0.1.0)

## Syntax

**C#**<br />
``` C#
[BrowsableAttribute(false)]
[EditorBrowsableAttribute(EditorBrowsableState.Advanced)]
public event MouseEventHandler MouseClick
```

**VB**<br />
``` VB
<BrowsableAttribute(false)>
<EditorBrowsableAttribute(EditorBrowsableState.Advanced)>
Public Event MouseClick As MouseEventHandler
```

**C++**<br />
``` C++
public:
[BrowsableAttribute(false)]
[EditorBrowsableAttribute(EditorBrowsableState::Advanced)]
 event MouseEventHandler^ MouseClick {
	void add (MouseEventHandler^ value);
	void remove (MouseEventHandler^ value);
}
```

**F#**<br />
``` F#
[<BrowsableAttribute(false)>]
[<EditorBrowsableAttribute(EditorBrowsableState.Advanced)>]
member MouseClick : IEvent<MouseEventHandler,
    MouseEventArgs>

```

<br />

#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/f3f19047" target="_blank">System.Windows.Forms.MouseEventHandler</a>

## See Also


#### Reference
<a href="T_Ekstrand_Windows_Forms_GroupBox">GroupBox Class</a><br /><a href="N_Ekstrand_Windows_Forms">Ekstrand.Windows.Forms Namespace</a><br />
# GroupBox.KeyDown Event
 

Occurs when the user presses a key while the GroupBox control has focus.

**Namespace:**&nbsp;<a href="N_Ekstrand_Windows_Forms">Ekstrand.Windows.Forms</a><br />**Assembly:**&nbsp;GroupBox (in GroupBox.dll) Version: 1.0.1.0 (1.0.1.0)

## Syntax

**C#**<br />
``` C#
[BrowsableAttribute(false)]
[EditorBrowsableAttribute(EditorBrowsableState.Advanced)]
public event KeyEventHandler KeyDown
```

**VB**<br />
``` VB
<BrowsableAttribute(false)>
<EditorBrowsableAttribute(EditorBrowsableState.Advanced)>
Public Event KeyDown As KeyEventHandler
```

**C++**<br />
``` C++
public:
[BrowsableAttribute(false)]
[EditorBrowsableAttribute(EditorBrowsableState::Advanced)]
 event KeyEventHandler^ KeyDown {
	void add (KeyEventHandler^ value);
	void remove (KeyEventHandler^ value);
}
```

**F#**<br />
``` F#
[<BrowsableAttribute(false)>]
[<EditorBrowsableAttribute(EditorBrowsableState.Advanced)>]
member KeyDown : IEvent<KeyEventHandler,
    KeyEventArgs>

```

<br />

#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ky89f287" target="_blank">System.Windows.Forms.KeyEventHandler</a>

## See Also


#### Reference
<a href="T_Ekstrand_Windows_Forms_GroupBox">GroupBox Class</a><br /><a href="N_Ekstrand_Windows_Forms">Ekstrand.Windows.Forms Namespace</a><br />
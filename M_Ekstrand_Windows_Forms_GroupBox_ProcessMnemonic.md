# GroupBox.ProcessMnemonic Method 
 

Processes a mnemonic character.

**Namespace:**&nbsp;<a href="N_Ekstrand_Windows_Forms">Ekstrand.Windows.Forms</a><br />**Assembly:**&nbsp;GroupBox (in GroupBox.dll) Version: 1.0.1.0 (1.0.1.0)

## Syntax

**C#**<br />
``` C#
protected override bool ProcessMnemonic(
	char charCode
)
```

**VB**<br />
``` VB
Protected Overrides Function ProcessMnemonic ( 
	charCode As Char
) As Boolean
```

**C++**<br />
``` C++
protected:
virtual bool ProcessMnemonic(
	wchar_t charCode
) override
```

**F#**<br />
``` F#
abstract ProcessMnemonic : 
        charCode : char -> bool 
override ProcessMnemonic : 
        charCode : char -> bool 
```

<br />

#### Parameters
&nbsp;<dl><dt>charCode</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">System.Char</a><br />The character to process.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the character was processed as a mnemonic by the control; otherwise, false.

## See Also


#### Reference
<a href="T_Ekstrand_Windows_Forms_GroupBox">GroupBox Class</a><br /><a href="N_Ekstrand_Windows_Forms">Ekstrand.Windows.Forms Namespace</a><br />
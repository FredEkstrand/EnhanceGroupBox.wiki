# InsideBorderElementsConverter.ConvertTo Method (ITypeDescriptorContext, CultureInfo, Object, Type)
 

Converts the given value object to the specified type, using the specified context and culture information.

**Namespace:**&nbsp;<a href="N_Ekstrand_Windows_Forms">Ekstrand.Windows.Forms</a><br />**Assembly:**&nbsp;GroupBox (in GroupBox.dll) Version: 1.0.1.0 (1.0.1.0)

## Syntax

**C#**<br />
``` C#
public override Object ConvertTo(
	ITypeDescriptorContext context,
	CultureInfo culture,
	Object value,
	Type destinationType
)
```

**VB**<br />
``` VB
Public Overrides Function ConvertTo ( 
	context As ITypeDescriptorContext,
	culture As CultureInfo,
	value As Object,
	destinationType As Type
) As Object
```

**C++**<br />
``` C++
public:
virtual Object^ ConvertTo(
	ITypeDescriptorContext^ context, 
	CultureInfo^ culture, 
	Object^ value, 
	Type^ destinationType
) override
```

**F#**<br />
``` F#
abstract ConvertTo : 
        context : ITypeDescriptorContext * 
        culture : CultureInfo * 
        value : Object * 
        destinationType : Type -> Object 
override ConvertTo : 
        context : ITypeDescriptorContext * 
        culture : CultureInfo * 
        value : Object * 
        destinationType : Type -> Object 
```

<br />

#### Parameters
&nbsp;<dl><dt>context</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8d4c9xy5" target="_blank">System.ComponentModel.ITypeDescriptorContext</a><br />An ITypeDescriptorContext that provides a format context.</dd><dt>culture</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/kx54z3k7" target="_blank">System.Globalization.CultureInfo</a><br />A CultureInfo. If null is passed, the current culture is assumed.</dd><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />The Object to convert.</dd><dt>destinationType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />The Type to convert the value parameter to.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a><br />An Object that represents the converted value.

## See Also


#### Reference
<a href="T_Ekstrand_Windows_Forms_InsideBorderElementsConverter">InsideBorderElementsConverter Class</a><br /><a href="Overload_Ekstrand_Windows_Forms_InsideBorderElementsConverter_ConvertTo">ConvertTo Overload</a><br /><a href="N_Ekstrand_Windows_Forms">Ekstrand.Windows.Forms Namespace</a><br />
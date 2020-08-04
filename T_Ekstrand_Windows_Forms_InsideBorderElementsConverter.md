# InsideBorderElementsConverter Class
 

Provides a type converter to convert InsideBorderElements objects to and from various other representations.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/x1z9x06x" target="_blank">System.ComponentModel.TypeConverter</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/fz9zy05k" target="_blank">System.ComponentModel.ExpandableObjectConverter</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Ekstrand.Windows.Forms.InsideBorderElementsConverter<br />
**Namespace:**&nbsp;<a href="N_Ekstrand_Windows_Forms">Ekstrand.Windows.Forms</a><br />**Assembly:**&nbsp;GroupBox (in GroupBox.dll) Version: 1.0.1.0 (1.0.1.0)

## Syntax

**C#**<br />
``` C#
public class InsideBorderElementsConverter : ExpandableObjectConverter
```

**VB**<br />
``` VB
Public Class InsideBorderElementsConverter
	Inherits ExpandableObjectConverter
```

**C++**<br />
``` C++
public ref class InsideBorderElementsConverter : public ExpandableObjectConverter
```

**F#**<br />
``` F#
type InsideBorderElementsConverter =  
    class
        inherit ExpandableObjectConverter
    end
```

<br />
The InsideBorderElementsConverter type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Windows_Forms_InsideBorderElementsConverter__ctor">InsideBorderElementsConverter</a></td><td>
Initializes a new instance of the InsideBorderElementsConverter class</td></tr></table>&nbsp;
<a href="#insideborderelementsconverter-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/92580th5" target="_blank">CanConvertFrom(Type)</a></td><td>
Returns whether this converter can convert an object of the given type to the type of this converter.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/x1z9x06x" target="_blank">TypeConverter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/y5th8ef6" target="_blank">CanConvertFrom(ITypeDescriptorContext, Type)</a></td><td>
Returns whether this converter can convert an object of the given type to the type of this converter, using the specified context.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/x1z9x06x" target="_blank">TypeConverter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/a1155ebw" target="_blank">CanConvertTo(Type)</a></td><td>
Returns whether this converter can convert the object to the specified type.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/x1z9x06x" target="_blank">TypeConverter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/h8xt3bse" target="_blank">CanConvertTo(ITypeDescriptorContext, Type)</a></td><td>
Returns whether this converter can convert the object to the specified type, using the specified context.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/x1z9x06x" target="_blank">TypeConverter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ef83h055" target="_blank">ConvertFrom(Object)</a></td><td>
Converts the given value to the type of this converter.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/x1z9x06x" target="_blank">TypeConverter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zb260h9b" target="_blank">ConvertFrom(ITypeDescriptorContext, CultureInfo, Object)</a></td><td>
Converts the given object to the type of this converter, using the specified context and culture information.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/x1z9x06x" target="_blank">TypeConverter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hceyy41f" target="_blank">ConvertFromInvariantString(String)</a></td><td>
Converts the given string to the type of this converter, using the invariant culture.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/x1z9x06x" target="_blank">TypeConverter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7279h7xs" target="_blank">ConvertFromInvariantString(ITypeDescriptorContext, String)</a></td><td>
Converts the given string to the type of this converter, using the invariant culture and the specified context.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/x1z9x06x" target="_blank">TypeConverter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/25ds5cb6" target="_blank">ConvertFromString(String)</a></td><td>
Converts the specified text to an object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/x1z9x06x" target="_blank">TypeConverter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/565ff3sw" target="_blank">ConvertFromString(ITypeDescriptorContext, String)</a></td><td>
Converts the given text to an object, using the specified context.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/x1z9x06x" target="_blank">TypeConverter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2kf8exy6" target="_blank">ConvertFromString(ITypeDescriptorContext, CultureInfo, String)</a></td><td>
Converts the given text to an object, using the specified context and culture information.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/x1z9x06x" target="_blank">TypeConverter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/y13battt" target="_blank">ConvertTo(Object, Type)</a></td><td>
Converts the given value object to the specified type, using the arguments.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/x1z9x06x" target="_blank">TypeConverter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Windows_Forms_InsideBorderElementsConverter_ConvertTo">ConvertTo(ITypeDescriptorContext, CultureInfo, Object, Type)</a></td><td>
Converts the given value object to the specified type, using the specified context and culture information.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/627w8xaa" target="_blank">TypeConverter.ConvertTo(ITypeDescriptorContext, CultureInfo, Object, Type)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/w3yk2e6k" target="_blank">ConvertToInvariantString(Object)</a></td><td>
Converts the specified value to a culture-invariant string representation.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/x1z9x06x" target="_blank">TypeConverter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/6xc1782a" target="_blank">ConvertToInvariantString(ITypeDescriptorContext, Object)</a></td><td>
Converts the specified value to a culture-invariant string representation, using the specified context.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/x1z9x06x" target="_blank">TypeConverter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/92ybstc2" target="_blank">ConvertToString(Object)</a></td><td>
Converts the specified value to a string representation.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/x1z9x06x" target="_blank">TypeConverter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/1w7yewa7" target="_blank">ConvertToString(ITypeDescriptorContext, Object)</a></td><td>
Converts the given value to a string representation, using the given context.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/x1z9x06x" target="_blank">TypeConverter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/8y9ba363" target="_blank">ConvertToString(ITypeDescriptorContext, CultureInfo, Object)</a></td><td>
Converts the given value to a string representation, using the specified context and culture information.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/x1z9x06x" target="_blank">TypeConverter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bx8d838t" target="_blank">CreateInstance(IDictionary)</a></td><td>
Re-creates an <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> given a set of property values for the object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/x1z9x06x" target="_blank">TypeConverter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4tz8f74s" target="_blank">CreateInstance(ITypeDescriptorContext, IDictionary)</a></td><td>
Creates an instance of the type that this <a href="http://msdn2.microsoft.com/en-us/library/x1z9x06x" target="_blank">TypeConverter</a> is associated with, using the specified context, given a set of property values for the object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/x1z9x06x" target="_blank">TypeConverter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> is equal to the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/aes84x51" target="_blank">GetConvertFromException</a></td><td>
Returns an exception to throw when a conversion cannot be performed.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/x1z9x06x" target="_blank">TypeConverter</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zaszsk1y" target="_blank">GetConvertToException</a></td><td>
Returns an exception to throw when a conversion cannot be performed.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/x1z9x06x" target="_blank">TypeConverter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/wd3a73dd" target="_blank">GetCreateInstanceSupported()</a></td><td>
Returns whether changing a value on this object requires a call to the <a href="http://msdn2.microsoft.com/en-us/library/bx8d838t" target="_blank">CreateInstance(IDictionary)</a> method to create a new value.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/x1z9x06x" target="_blank">TypeConverter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ksc29xs7" target="_blank">GetCreateInstanceSupported(ITypeDescriptorContext)</a></td><td>
Returns whether changing a value on this object requires a call to <a href="http://msdn2.microsoft.com/en-us/library/bx8d838t" target="_blank">CreateInstance(IDictionary)</a> to create a new value, using the specified context.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/x1z9x06x" target="_blank">TypeConverter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as a hash function for a particular type.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/fh8bbs91" target="_blank">GetProperties(Object)</a></td><td>
Returns a collection of properties for the type of array specified by the value parameter.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/x1z9x06x" target="_blank">TypeConverter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/yszc48z4" target="_blank">GetProperties(ITypeDescriptorContext, Object)</a></td><td>
Returns a collection of properties for the type of array specified by the value parameter, using the specified context.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/x1z9x06x" target="_blank">TypeConverter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/9k32yxw5" target="_blank">GetProperties(ITypeDescriptorContext, Object, Attribute[])</a></td><td>
Gets a collection of properties for the type of object specified by the value parameter.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/fz9zy05k" target="_blank">ExpandableObjectConverter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7afsdzes" target="_blank">GetPropertiesSupported()</a></td><td>
Returns whether this object supports properties.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/x1z9x06x" target="_blank">TypeConverter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/cb23b5bf" target="_blank">GetPropertiesSupported(ITypeDescriptorContext)</a></td><td>
Gets a value indicating whether this object supports properties using the specified context.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/fz9zy05k" target="_blank">ExpandableObjectConverter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/k5079aa5" target="_blank">GetStandardValues()</a></td><td>
Returns a collection of standard values from the default context for the data type this type converter is designed for.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/x1z9x06x" target="_blank">TypeConverter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/6d5c913f" target="_blank">GetStandardValues(ITypeDescriptorContext)</a></td><td>
Returns a collection of standard values for the data type this type converter is designed for when provided with a format context.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/x1z9x06x" target="_blank">TypeConverter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ec10dksk" target="_blank">GetStandardValuesExclusive()</a></td><td>
Returns whether the collection of standard values returned from <a href="http://msdn2.microsoft.com/en-us/library/k5079aa5" target="_blank">GetStandardValues()</a> is an exclusive list.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/x1z9x06x" target="_blank">TypeConverter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/b825831z" target="_blank">GetStandardValuesExclusive(ITypeDescriptorContext)</a></td><td>
Returns whether the collection of standard values returned from <a href="http://msdn2.microsoft.com/en-us/library/k5079aa5" target="_blank">GetStandardValues()</a> is an exclusive list of possible values, using the specified context.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/x1z9x06x" target="_blank">TypeConverter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/94t8fch0" target="_blank">GetStandardValuesSupported()</a></td><td>
Returns whether this object supports a standard set of values that can be picked from a list.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/x1z9x06x" target="_blank">TypeConverter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/6178y228" target="_blank">GetStandardValuesSupported(ITypeDescriptorContext)</a></td><td>
Returns whether this object supports a standard set of values that can be picked from a list, using the specified context.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/x1z9x06x" target="_blank">TypeConverter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/tez461eb" target="_blank">IsValid(Object)</a></td><td>
Returns whether the given value object is valid for this type.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/x1z9x06x" target="_blank">TypeConverter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/5z76f169" target="_blank">IsValid(ITypeDescriptorContext, Object)</a></td><td>
Returns whether the given value object is valid for this type and for the specified context.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/x1z9x06x" target="_blank">TypeConverter</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/55d6yhs3" target="_blank">SortProperties</a></td><td>
Sorts a collection of properties.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/x1z9x06x" target="_blank">TypeConverter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#insideborderelementsconverter-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Ekstrand_Windows_Forms">Ekstrand.Windows.Forms Namespace</a><br />
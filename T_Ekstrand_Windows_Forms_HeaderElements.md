# HeaderElements Class
 

Properties grouped for rendering group box header area.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Ekstrand.Windows.Forms.HeaderElements<br />
**Namespace:**&nbsp;<a href="N_Ekstrand_Windows_Forms">Ekstrand.Windows.Forms</a><br />**Assembly:**&nbsp;GroupBox (in GroupBox.dll) Version: 1.0.1.0 (1.0.1.0)

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
[TypeConverterAttribute(typeof(HeaderElementsConverter))]
public class HeaderElements : IHeaderElements
```

**VB**<br />
``` VB
<SerializableAttribute>
<TypeConverterAttribute(GetType(HeaderElementsConverter))>
Public Class HeaderElements
	Implements IHeaderElements
```

**C++**<br />
``` C++
[SerializableAttribute]
[TypeConverterAttribute(typeof(HeaderElementsConverter))]
public ref class HeaderElements : IHeaderElements
```

**F#**<br />
``` F#
[<SerializableAttribute>]
[<TypeConverterAttribute(typeof(HeaderElementsConverter))>]
type HeaderElements =  
    class
        interface IHeaderElements
    end
```

<br />
The HeaderElements type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Windows_Forms_HeaderElements__ctor">HeaderElements</a></td><td>
Initializes a new instance of the HeaderElements class.</td></tr></table>&nbsp;
<a href="#headerelements-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Windows_Forms_HeaderElements_BackColor">BackColor</a></td><td>
Gets or sets color of the text background.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Windows_Forms_HeaderElements_BorderColor">BorderColor</a></td><td>
Gets or sets color of the border in the text header area.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Windows_Forms_HeaderElements_BorderCorners">BorderCorners</a></td><td>
Gets or sets the corners to have a rounded edge.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Windows_Forms_HeaderElements_DashCap">DashCap</a></td><td>
Specifies the type of graphic shape to use on both ends of each dash in a dashed line.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Windows_Forms_HeaderElements_DashOffset">DashOffset</a></td><td>
Gets or sets the distance from the start of a line to the beginning of a dash pattern.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Windows_Forms_HeaderElements_DashPattern">DashPattern</a></td><td>
Gets or sets an array of custom dashes and spaces.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Windows_Forms_HeaderElements_DashStyle">DashStyle</a></td><td>
Gets or sets the style used for dashed lines drawn.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Windows_Forms_HeaderElements_GradientEndColor">GradientEndColor</a></td><td>
Gets or sets the gradient end color.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Windows_Forms_HeaderElements_GradientMode">GradientMode</a></td><td>
Gets or sets the gradient mode.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Windows_Forms_HeaderElements_GradientStartColor">GradientStartColor</a></td><td>
Gets or sets the gradient start color.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Windows_Forms_HeaderElements_Radius">Radius</a></td><td>
Gets or sets the radius for each corner.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Windows_Forms_HeaderElements_TextAlignment">TextAlignment</a></td><td>
Gets or sets the text aligment.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Windows_Forms_HeaderElements_Width">Width</a></td><td>
Gets or sets the width of the border.</td></tr></table>&nbsp;
<a href="#headerelements-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> is equal to the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as a hash function for a particular type.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Windows_Forms_HeaderElements_OnRaisePropertyChanged">OnRaisePropertyChanged</a></td><td>
Occurs when the value for one of the class property changes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#headerelements-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_Ekstrand_Windows_Forms_HeaderElements_RaisePropertyChanged">RaisePropertyChanged</a></td><td>
Occurs when the value for one of the class property changes.</td></tr></table>&nbsp;
<a href="#headerelements-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Ekstrand_Windows_Forms">Ekstrand.Windows.Forms Namespace</a><br />
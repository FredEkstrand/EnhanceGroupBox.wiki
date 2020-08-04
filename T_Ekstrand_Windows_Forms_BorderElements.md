# BorderElements Class
 

Properties grouped for border appearance


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Ekstrand.Windows.Forms.BorderElements<br />
**Namespace:**&nbsp;<a href="N_Ekstrand_Windows_Forms">Ekstrand.Windows.Forms</a><br />**Assembly:**&nbsp;GroupBox (in GroupBox.dll) Version: 1.0.1.0 (1.0.1.0)

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
[TypeConverterAttribute(typeof(BorderElementsConverter))]
public class BorderElements : IBorderElements
```

**VB**<br />
``` VB
<SerializableAttribute>
<TypeConverterAttribute(GetType(BorderElementsConverter))>
Public Class BorderElements
	Implements IBorderElements
```

**C++**<br />
``` C++
[SerializableAttribute]
[TypeConverterAttribute(typeof(BorderElementsConverter))]
public ref class BorderElements : IBorderElements
```

**F#**<br />
``` F#
[<SerializableAttribute>]
[<TypeConverterAttribute(typeof(BorderElementsConverter))>]
type BorderElements =  
    class
        interface IBorderElements
    end
```

<br />
The BorderElements type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Windows_Forms_BorderElements__ctor">BorderElements</a></td><td>
Initializes a new instance of the BorderElements class.</td></tr></table>&nbsp;
<a href="#borderelements-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Windows_Forms_BorderElements_BackColor">BackColor</a></td><td>
In Excitative style the border back color.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Windows_Forms_BorderElements_BorderColor">BorderColor</a></td><td>
Color of the border.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Windows_Forms_BorderElements_BorderCorners">BorderCorners</a></td><td>
Corners to have a rounded appearance.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Windows_Forms_BorderElements_DashCap">DashCap</a></td><td>
Specifies the type of graphic shape to use on both ends of each dash in a dashed line.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Windows_Forms_BorderElements_DashOffset">DashOffset</a></td><td>
Gets or sets the distance from the start of a line to the beginning of a dash pattern.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Windows_Forms_BorderElements_DashPattern">DashPattern</a></td><td>
Gets or sets an array of custom dashes and spaces.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Windows_Forms_BorderElements_DashStyle">DashStyle</a></td><td>
Gets or sets the style used for dashed lines drawn.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Windows_Forms_BorderElements_Radius">Radius</a></td><td>
Gets or sets the radius for each corner.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Windows_Forms_BorderElements_Width">Width</a></td><td>
Gets or sets the width of the border.</td></tr></table>&nbsp;
<a href="#borderelements-class">Back to Top</a>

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
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Windows_Forms_BorderElements_OnRaisePropertyChanged">OnRaisePropertyChanged</a></td><td>
Occurs when the value for one of the class property changes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#borderelements-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_Ekstrand_Windows_Forms_BorderElements_RaisePropertyChanged">RaisePropertyChanged</a></td><td>
Occurs when the value for one of the class property changes.</td></tr></table>&nbsp;
<a href="#borderelements-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Ekstrand_Windows_Forms">Ekstrand.Windows.Forms Namespace</a><br />
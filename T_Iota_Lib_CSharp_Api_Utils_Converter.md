# Converter Class
 

This class provides a set of utility methods to are used to convert between different formats


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Iota.Lib.CSharp.Api.Utils.Converter<br />
**Namespace:**&nbsp;<a href="N_Iota_Lib_CSharp_Api_Utils">Iota.Lib.CSharp.Api.Utils</a><br />**Assembly:**&nbsp;IotaApi (in IotaApi.dll) Version: 0.9.0.36845 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public class Converter
```

The Converter type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_Utils_Converter__ctor">Converter</a></td><td>
Initializes a new instance of the Converter class</td></tr></table>&nbsp;
<a href="#converter-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Iota_Lib_CSharp_Api_Utils_Converter_CopyTrits_1">CopyTrits(String, Int32[])</a></td><td>
Copies the trits from the input string into the destination array</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Iota_Lib_CSharp_Api_Utils_Converter_CopyTrits">CopyTrits(Int64, Int32[], Int32, Int32)</a></td><td>
Copies the trits in long representation into the destination array</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Iota_Lib_CSharp_Api_Utils_Converter_GetTrits">GetTrits</a></td><td>
Gets the trits from the specified bytes and stores it into the provided trits array</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Iota_Lib_CSharp_Api_Utils_Converter_Increment">Increment</a></td><td>
Increments the specified trits.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Iota_Lib_CSharp_Api_Utils_Converter_ToBytes">ToBytes(Int32[])</a></td><td>
Converts the specified trits to trytes</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Iota_Lib_CSharp_Api_Utils_Converter_ToBytes_1">ToBytes(Int32[], Int32, Int32)</a></td><td>
Converts the specified trits array to bytes</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Iota_Lib_CSharp_Api_Utils_Converter_ToLongValue">ToLongValue</a></td><td>
Converts the specified trits to its corresponding integer value</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Iota_Lib_CSharp_Api_Utils_Converter_ToTrits">ToTrits(String)</a></td><td>
Converts the specified trinary encoded trytes string to trits</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Iota_Lib_CSharp_Api_Utils_Converter_ToTrits_1">ToTrits(String, Int32)</a></td><td>
Converts the specified trinary encoded string into a trits array of the specified length. If the trytes string results in a shorter then specified trits array, then the remainder is padded we zeroes</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Iota_Lib_CSharp_Api_Utils_Converter_ToTritsString">ToTritsString</a></td><td>
Converts the specified trinary encoded string into trits</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Iota_Lib_CSharp_Api_Utils_Converter_ToTrytes">ToTrytes(Int32[])</a></td><td>
Converts the trits array to a trytes string</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Iota_Lib_CSharp_Api_Utils_Converter_ToTrytes_1">ToTrytes(Int32[], Int32, Int32)</a></td><td>
Converts the trits array to a trytes string</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Iota_Lib_CSharp_Api_Utils_Converter_ToTryteValue">ToTryteValue</a></td><td>
Converts the specified trits array to trytes in integer representation</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Iota_Lib_CSharp_Api_Utils_Converter_ToValue">ToValue</a></td><td>
Converts the specified trits to its corresponding integer value</td></tr></table>&nbsp;
<a href="#converter-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_Iota_Lib_CSharp_Api_Utils_Converter_MaxTritValue">MaxTritValue</a></td><td>
The maximum trit value</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_Iota_Lib_CSharp_Api_Utils_Converter_MinTritValue">MinTritValue</a></td><td>
The minimum trit value</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_Iota_Lib_CSharp_Api_Utils_Converter_NumberOfTritsInAByte">NumberOfTritsInAByte</a></td><td>
The number of trits in a byte</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_Iota_Lib_CSharp_Api_Utils_Converter_NumberOfTritsInATryte">NumberOfTritsInATryte</a></td><td>
The number of trits in a tryte</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_Iota_Lib_CSharp_Api_Utils_Converter_Radix">Radix</a></td><td>
The radix</td></tr></table>&nbsp;
<a href="#converter-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Iota_Lib_CSharp_Api_Utils">Iota.Lib.CSharp.Api.Utils Namespace</a><br />
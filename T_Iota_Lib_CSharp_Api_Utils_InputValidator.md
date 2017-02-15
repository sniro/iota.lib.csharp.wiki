# InputValidator Class
 

This class provides methods to validate the parameters of different iota API methods


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Iota.Lib.CSharp.Api.Utils.InputValidator<br />
**Namespace:**&nbsp;<a href="N_Iota_Lib_CSharp_Api_Utils">Iota.Lib.CSharp.Api.Utils</a><br />**Assembly:**&nbsp;IotaApi (in IotaApi.dll) Version: 0.9.0.36845 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static class InputValidator
```

The InputValidator type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Iota_Lib_CSharp_Api_Utils_InputValidator_CheckAddress">CheckAddress</a></td><td>
Checks whether the specified address is an address and throws and exception if the address is invalid</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Iota_Lib_CSharp_Api_Utils_InputValidator_CheckIfArrayOfTrytes">CheckIfArrayOfTrytes</a></td><td>
Checks if the specified array is an array of trytes. If not an exception is thrown.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Iota_Lib_CSharp_Api_Utils_InputValidator_CheckIfValidSeed">CheckIfValidSeed</a></td><td>
Checks if the seed is valid. If not, an exception is thrown.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Iota_Lib_CSharp_Api_Utils_InputValidator_CheckTransferArray">CheckTransferArray</a></td><td>
Checks the specified specified transfers are valid. If not, an exception is thrown.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Iota_Lib_CSharp_Api_Utils_InputValidator_IsAddress">IsAddress</a></td><td>
Determines whether the specified string is an adrdress.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Iota_Lib_CSharp_Api_Utils_InputValidator_IsArrayOfHashes">IsArrayOfHashes</a></td><td>
Determines whether the specified array contains only valid hashes</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Iota_Lib_CSharp_Api_Utils_InputValidator_IsArrayOfTrytes">IsArrayOfTrytes</a></td><td>
Determines whether the specified string array contains only trytes</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Iota_Lib_CSharp_Api_Utils_InputValidator_IsNinesTrytes">IsNinesTrytes</a></td><td>
Determines whether the specified string consist only of '9'.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Iota_Lib_CSharp_Api_Utils_InputValidator_IsTransfersCollectionValid">IsTransfersCollectionValid</a></td><td>
Determines whether the specified transfers are valid</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Iota_Lib_CSharp_Api_Utils_InputValidator_IsTrytes">IsTrytes</a></td><td>
Determines whether the specified string contains only characters from the trytes alphabet (see <a href="F_Iota_Lib_CSharp_Api_Utils_Constants_TryteAlphabet">TryteAlphabet</a>)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Iota_Lib_CSharp_Api_Utils_InputValidator_IsValidTransfer">IsValidTransfer</a></td><td>
Determines whether the specified transfer is valid.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Iota_Lib_CSharp_Api_Utils_InputValidator_IsValue">IsValue</a></td><td>
Determines whether the specified string represents an integer value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Iota_Lib_CSharp_Api_Utils_InputValidator_PadSeedIfNecessary">PadSeedIfNecessary</a></td><td>
Pads the seed if necessary.</td></tr></table>&nbsp;
<a href="#inputvalidator-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Iota_Lib_CSharp_Api_Utils">Iota.Lib.CSharp.Api.Utils Namespace</a><br />
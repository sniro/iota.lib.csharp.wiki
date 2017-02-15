# Bundle Class
 

This class represents a Bundle, a set of transactions


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Iota.Lib.CSharp.Api.Model.Bundle<br />
**Namespace:**&nbsp;<a href="N_Iota_Lib_CSharp_Api_Model">Iota.Lib.CSharp.Api.Model</a><br />**Assembly:**&nbsp;IotaApi (in IotaApi.dll) Version: 0.9.0.36845 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public class Bundle : IComparable<Bundle>
```

The Bundle type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_Model_Bundle__ctor">Bundle()</a></td><td>
Initializes a new instance of the Bundle class without transactions.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_Model_Bundle__ctor_1">Bundle(List(Transaction), Int32)</a></td><td>
Initializes a new instance of the Bundle class.</td></tr></table>&nbsp;
<a href="#bundle-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Iota_Lib_CSharp_Api_Model_Bundle_Item">Item</a></td><td>
Gets the <a href="T_Iota_Lib_CSharp_Api_Model_Transaction">Transaction</a> at the specified index.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Iota_Lib_CSharp_Api_Model_Bundle_Length">Length</a></td><td>
Gets or sets the length of the bundle</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Iota_Lib_CSharp_Api_Model_Bundle_Transactions">Transactions</a></td><td>
Gets or sets the transactions.</td></tr></table>&nbsp;
<a href="#bundle-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_Model_Bundle_AddEntry">AddEntry</a></td><td>
Adds a bundle entry</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_Model_Bundle_AddTrytes">AddTrytes</a></td><td>
Adds the trytes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_Model_Bundle_CompareTo">CompareTo</a></td><td>
Compares the current object with another object of the same type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_Model_Bundle_FinalizeBundle">FinalizeBundle()</a></td><td>
Finalizes the bundle.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_Model_Bundle_FinalizeBundle_1">FinalizeBundle(ICurl)</a></td><td>
Finalizes the bundle using the specified curl implementation</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_Model_Bundle_NormalizedBundle">NormalizedBundle</a></td><td>
Normalizeds the bundle.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_Model_Bundle_ToString">ToString</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">Object.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#bundle-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Iota_Lib_CSharp_Api_Model">Iota.Lib.CSharp.Api.Model Namespace</a><br />
# AttachToTangleRequest Class
 

This class represents the core API request 'AttachToTangle'. It is used to attach trytes to the tangle.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_Iota_Lib_CSharp_Api_Core_IotaRequest">Iota.Lib.CSharp.Api.Core.IotaRequest</a><br />&nbsp;&nbsp;&nbsp;&nbsp;Iota.Lib.CSharp.Api.Core.AttachToTangleRequest<br />
**Namespace:**&nbsp;<a href="N_Iota_Lib_CSharp_Api_Core">Iota.Lib.CSharp.Api.Core</a><br />**Assembly:**&nbsp;IotaApi (in IotaApi.dll) Version: 0.9.0.36845 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public class AttachToTangleRequest : IotaRequest
```

The AttachToTangleRequest type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_Core_AttachToTangleRequest__ctor">AttachToTangleRequest</a></td><td>
Initializes a new instance of the AttachToTangleRequest class.</td></tr></table>&nbsp;
<a href="#attachtotanglerequest-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Iota_Lib_CSharp_Api_Core_AttachToTangleRequest_BranchTransaction">BranchTransaction</a></td><td>
Branch transaction to approve.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Iota_Lib_CSharp_Api_Core_IotaRequest_Command">Command</a></td><td>
Gets or sets the command.
 (Inherited from <a href="T_Iota_Lib_CSharp_Api_Core_IotaRequest">IotaRequest</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Iota_Lib_CSharp_Api_Core_AttachToTangleRequest_MinWeightMagnitude">MinWeightMagnitude</a></td><td>
Proof of Work intensity. Minimum value is 18</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Iota_Lib_CSharp_Api_Core_AttachToTangleRequest_TrunkTransaction">TrunkTransaction</a></td><td>
Trunk transaction to approve.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Iota_Lib_CSharp_Api_Core_AttachToTangleRequest_Trytes">Trytes</a></td><td>
List of trytes (raw transaction data) to attach to the tangle.</td></tr></table>&nbsp;
<a href="#attachtotanglerequest-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_Core_AttachToTangleRequest_ToString">ToString</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">Object.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#attachtotanglerequest-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Iota_Lib_CSharp_Api_Core">Iota.Lib.CSharp.Api.Core Namespace</a><br />
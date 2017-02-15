# IotaCoreApi Class
 

This class provides access to the Iota core API


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Iota.Lib.CSharp.Api.Core.IotaCoreApi<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Iota_Lib_CSharp_Api_IotaApi">Iota.Lib.CSharp.Api.IotaApi</a><br />
**Namespace:**&nbsp;<a href="N_Iota_Lib_CSharp_Api_Core">Iota.Lib.CSharp.Api.Core</a><br />**Assembly:**&nbsp;IotaApi (in IotaApi.dll) Version: 0.9.0.36845 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public class IotaCoreApi
```

The IotaCoreApi type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_Core_IotaCoreApi__ctor">IotaCoreApi</a></td><td>
Creates a core api object that uses the specified connection settings to connect to a node</td></tr></table>&nbsp;
<a href="#iotacoreapi-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_Core_IotaCoreApi_AddNeighbors">AddNeighbors</a></td><td>
Adds the neighbor(s) to the node. It should be noted that this is only temporary, and the added neighbors will be removed from your set of neighbors after you relaunch IRI.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_Core_IotaCoreApi_AttachToTangle">AttachToTangle</a></td><td>
Attaches the specified transactions (trytes) to the Tangle by doing Proof of Work. You need to supply branchTransaction as well as trunkTransaction (basically the tips which you're going to validate and reference with this transaction) - both of which you'll get through the getTransactionsToApprove API call.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_Core_IotaCoreApi_BroadcastTransactions">BroadcastTransactions</a></td><td>
Broadcasts the transactions.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_Core_IotaCoreApi_FindTransactions">FindTransactions</a></td><td>
Finds the transactions using the specified arguments as search criteria</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_Core_IotaCoreApi_GetBalances">GetBalances</a></td><td>
Gets the balances.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_Core_IotaCoreApi_GetInclusionStates">GetInclusionStates</a></td><td>
Gets the inclusion states.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_Core_IotaCoreApi_GetNeighbors">GetNeighbors</a></td><td>
Gets the neighbors the node is connected to</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_Core_IotaCoreApi_GetNodeInfo">GetNodeInfo</a></td><td>
Gets the node information.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_Core_IotaCoreApi_GetTips">GetTips</a></td><td>
Gets the tips.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_Core_IotaCoreApi_GetTransactionsToApprove">GetTransactionsToApprove</a></td><td>
Gets the transactions to approve.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_Core_IotaCoreApi_GetTrytes">GetTrytes</a></td><td>
Gets the raw transaction data (trytes) of a specific transaction. These trytes can then be easily converted into the actual transaction object using the constructor of Transaction</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_Core_IotaCoreApi_InterruptAttachingToTangle">InterruptAttachingToTangle</a></td><td>
Interrupts and completely aborts the attachToTangle process.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_Core_IotaCoreApi_RemoveNeighbors">RemoveNeighbors</a></td><td>
Removes the neighbor(s) from the node.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_Core_IotaCoreApi_StoreTransactions">StoreTransactions</a></td><td>
Stores the specified transactions in trytes into the local storage. The trytes to be used for this call are returned by attachToTangle.</td></tr></table>&nbsp;
<a href="#iotacoreapi-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Iota_Lib_CSharp_Api_Core">Iota.Lib.CSharp.Api.Core Namespace</a><br />
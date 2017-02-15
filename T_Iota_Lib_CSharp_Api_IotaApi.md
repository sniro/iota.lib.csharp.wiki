# IotaApi Class
 

This class provides access to the core API methods and the proposed calls


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_Iota_Lib_CSharp_Api_Core_IotaCoreApi">Iota.Lib.CSharp.Api.Core.IotaCoreApi</a><br />&nbsp;&nbsp;&nbsp;&nbsp;Iota.Lib.CSharp.Api.IotaApi<br />
**Namespace:**&nbsp;<a href="N_Iota_Lib_CSharp_Api">Iota.Lib.CSharp.Api</a><br />**Assembly:**&nbsp;IotaApi (in IotaApi.dll) Version: 0.9.0.36845 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public class IotaApi : IotaCoreApi
```

The IotaApi type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_IotaApi__ctor">IotaApi(String, Int32)</a></td><td>
Creates an api object that uses the specified connection settings to connect to a node</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_IotaApi__ctor_1">IotaApi(String, Int32, ICurl)</a></td><td>
Creates an api object that uses the specified connection settings to connect to a node</td></tr></table>&nbsp;
<a href="#iotaapi-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_Core_IotaCoreApi_AddNeighbors">AddNeighbors</a></td><td>
Adds the neighbor(s) to the node. It should be noted that this is only temporary, and the added neighbors will be removed from your set of neighbors after you relaunch IRI.
 (Inherited from <a href="T_Iota_Lib_CSharp_Api_Core_IotaCoreApi">IotaCoreApi</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_Core_IotaCoreApi_AttachToTangle">AttachToTangle</a></td><td>
Attaches the specified transactions (trytes) to the Tangle by doing Proof of Work. You need to supply branchTransaction as well as trunkTransaction (basically the tips which you're going to validate and reference with this transaction) - both of which you'll get through the getTransactionsToApprove API call.
 (Inherited from <a href="T_Iota_Lib_CSharp_Api_Core_IotaCoreApi">IotaCoreApi</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_IotaApi_BroadcastAndStore">BroadcastAndStore</a></td><td>
Wrapper function that broadcasts and stores the specified trytes</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_Core_IotaCoreApi_BroadcastTransactions">BroadcastTransactions</a></td><td>
Broadcasts the transactions.
 (Inherited from <a href="T_Iota_Lib_CSharp_Api_Core_IotaCoreApi">IotaCoreApi</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_IotaApi_FindTransactionObjects">FindTransactionObjects</a></td><td>
Finds the transaction objects.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_IotaApi_FindTransactionObjectsByBundle">FindTransactionObjectsByBundle</a></td><td>
Finds the transaction objects by bundle.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_Core_IotaCoreApi_FindTransactions">FindTransactions</a></td><td>
Finds the transactions using the specified arguments as search criteria
 (Inherited from <a href="T_Iota_Lib_CSharp_Api_Core_IotaCoreApi">IotaCoreApi</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_IotaApi_FindTransactionsByAddresses">FindTransactionsByAddresses</a></td><td>
Finds the transactions by addresses.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_IotaApi_FindTransactionsByApprovees">FindTransactionsByApprovees</a></td><td>
Finds the transactions by approvees.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_IotaApi_FindTransactionsByBundles">FindTransactionsByBundles</a></td><td>
Finds the transactions by bundles.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_IotaApi_FindTransactionsByDigests">FindTransactionsByDigests</a></td><td>
Finds the transactions by digests.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_Core_IotaCoreApi_GetBalances">GetBalances</a></td><td>
Gets the balances.
 (Inherited from <a href="T_Iota_Lib_CSharp_Api_Core_IotaCoreApi">IotaCoreApi</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_IotaApi_GetBundle">GetBundle</a></td><td>
This function returns the bundle which is associated with a transaction. Input can by any type of transaction (tail and non-tail). If there are conflicting bundles (because of a replay for example) it will return multiple bundles. It also does important validation checking (signatures, sum, order) to ensure that the correct bundle is returned.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_Core_IotaCoreApi_GetInclusionStates">GetInclusionStates</a></td><td>
Gets the inclusion states.
 (Inherited from <a href="T_Iota_Lib_CSharp_Api_Core_IotaCoreApi">IotaCoreApi</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_IotaApi_GetInputs">GetInputs</a></td><td>
Gets all possible inputs of a seed and returns them with the total balance. This is either done deterministically (by genearating all addresses until findTransactions is empty and doing getBalances), or by providing a key range to use for searching through.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_IotaApi_GetLatestInclusion">GetLatestInclusion</a></td><td>
Gets the latest inclusion.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_Core_IotaCoreApi_GetNeighbors">GetNeighbors</a></td><td>
Gets the neighbors the node is connected to
 (Inherited from <a href="T_Iota_Lib_CSharp_Api_Core_IotaCoreApi">IotaCoreApi</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_IotaApi_GetNewAddress">GetNewAddress</a></td><td>
Generates a new address from a seed and returns the remainderAddress. This is either done deterministically, or by providing the index of the new remainderAddress</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_Core_IotaCoreApi_GetNodeInfo">GetNodeInfo</a></td><td>
Gets the node information.
 (Inherited from <a href="T_Iota_Lib_CSharp_Api_Core_IotaCoreApi">IotaCoreApi</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_Core_IotaCoreApi_GetTips">GetTips</a></td><td>
Gets the tips.
 (Inherited from <a href="T_Iota_Lib_CSharp_Api_Core_IotaCoreApi">IotaCoreApi</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_IotaApi_GetTransactionsObjects">GetTransactionsObjects</a></td><td>
Gets the transactions objects.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_Core_IotaCoreApi_GetTransactionsToApprove">GetTransactionsToApprove</a></td><td>
Gets the transactions to approve.
 (Inherited from <a href="T_Iota_Lib_CSharp_Api_Core_IotaCoreApi">IotaCoreApi</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_IotaApi_GetTransfers">GetTransfers</a></td><td>
Gets the transfers which are associated with a seed. The transfers are determined by either calculating deterministically which addresses were already used, or by providing a list of indexes to get the transfers from.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_Core_IotaCoreApi_GetTrytes">GetTrytes</a></td><td>
Gets the raw transaction data (trytes) of a specific transaction. These trytes can then be easily converted into the actual transaction object using the constructor of Transaction
 (Inherited from <a href="T_Iota_Lib_CSharp_Api_Core_IotaCoreApi">IotaCoreApi</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_Core_IotaCoreApi_InterruptAttachingToTangle">InterruptAttachingToTangle</a></td><td>
Interrupts and completely aborts the attachToTangle process.
 (Inherited from <a href="T_Iota_Lib_CSharp_Api_Core_IotaCoreApi">IotaCoreApi</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_IotaApi_PrepareTransfers">PrepareTransfers</a></td><td>
Main purpose of this function is to get an array of transfer objects as input, and then prepare the transfer by generating the correct bundle, as well as choosing and signing the inputs if necessary (if it's a value transfer). The output of this function is an array of the raw transaction data (trytes)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_Core_IotaCoreApi_RemoveNeighbors">RemoveNeighbors</a></td><td>
Removes the neighbor(s) from the node.
 (Inherited from <a href="T_Iota_Lib_CSharp_Api_Core_IotaCoreApi">IotaCoreApi</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_IotaApi_ReplayBundle">ReplayBundle</a></td><td>
Replays the bundle.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_IotaApi_SendTransfer">SendTransfer</a></td><td>
Wrapper function that basically does prepareTransfers, as well as attachToTangle and finally, it broadcasts and stores the transactions locally.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_IotaApi_SendTrytes">SendTrytes</a></td><td>
Sends the trytes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Iota_Lib_CSharp_Api_Core_IotaCoreApi_StoreTransactions">StoreTransactions</a></td><td>
Stores the specified transactions in trytes into the local storage. The trytes to be used for this call are returned by attachToTangle.
 (Inherited from <a href="T_Iota_Lib_CSharp_Api_Core_IotaCoreApi">IotaCoreApi</a>.)</td></tr></table>&nbsp;
<a href="#iotaapi-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Iota_Lib_CSharp_Api">Iota.Lib.CSharp.Api Namespace</a><br />
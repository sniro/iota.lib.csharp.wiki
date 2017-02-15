# IotaCoreApi.RemoveNeighbors Method 
 

Removes the neighbor(s) from the node.

**Namespace:**&nbsp;<a href="N_Iota_Lib_CSharp_Api_Core">Iota.Lib.CSharp.Api.Core</a><br />**Assembly:**&nbsp;IotaApi (in IotaApi.dll) Version: 0.9.0.36845 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public RemoveNeighborsResponse RemoveNeighbors(
	params string[] uris
)
```


#### Parameters
&nbsp;<dl><dt>uris</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a>[]<br />The uris of the neighbors to add. The URI (Unique Resource Identification) format is "udp://IPADDRESS:PORT"</dd></dl>

#### Return Value
Type: <a href="T_Iota_Lib_CSharp_Api_Core_RemoveNeighborsResponse">RemoveNeighborsResponse</a><br />Returns the number of remvoved neighbors

## See Also


#### Reference
<a href="T_Iota_Lib_CSharp_Api_Core_IotaCoreApi">IotaCoreApi Class</a><br /><a href="N_Iota_Lib_CSharp_Api_Core">Iota.Lib.CSharp.Api.Core Namespace</a><br />
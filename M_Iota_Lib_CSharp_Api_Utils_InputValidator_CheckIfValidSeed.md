# InputValidator.CheckIfValidSeed Method 
 

Checks if the seed is valid. If not, an exception is thrown.

**Namespace:**&nbsp;<a href="N_Iota_Lib_CSharp_Api_Utils">Iota.Lib.CSharp.Api.Utils</a><br />**Assembly:**&nbsp;IotaApi (in IotaApi.dll) Version: 0.9.0.36845 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static void CheckIfValidSeed(
	string seed
)
```


#### Parameters
&nbsp;<dl><dt>seed</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The seed.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="T_Iota_Lib_CSharp_Api_Exception_IllegalStateException">IllegalStateException</a></td><td>Invalid Seed: Format not in trytes or Invalid Seed: Seed too long</td></tr></table>

## See Also


#### Reference
<a href="T_Iota_Lib_CSharp_Api_Utils_InputValidator">InputValidator Class</a><br /><a href="N_Iota_Lib_CSharp_Api_Utils">Iota.Lib.CSharp.Api.Utils Namespace</a><br />
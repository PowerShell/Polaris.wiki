Sets a header for the response.

Example:

```PowerShell
New-GetRoute -Path "/helloworld" -ScriptBlock {
    param($request,$response);
    
    $json = @{ wow = "hey" }
    
    $response.SetHeader("test","header");
    
    $response.Json((ConvertTo-Json $json));
}
```
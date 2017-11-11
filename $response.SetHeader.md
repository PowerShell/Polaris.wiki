Sets a header for the response.

Example:

```PowerShell
New-GetRoute -Path "/helloworld" -ScriptBlock {
    $json = @{ wow = "hey" }
    
    $response.SetHeader("test","header");
    
    $response.Json((ConvertTo-Json $json));
}
```
Sets the content type for the response.

Example:

```PowerShell
New-GetRoute -Path "/helloworld" -ScriptBlock {
    param($request,$response);
    
    $json = @{ wow = "hey" }
    $response.SetContentType("application/json");
    
    $response.Send((ConvertTo-Json $json));
}
```
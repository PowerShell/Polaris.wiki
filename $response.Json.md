Sets the content of the response.

This modifies the ContentType but does not modify the StatusCode. They will be set to:

ContentType: "application/json"
StatusCode: 200

Example:

```PowerShell
New-GetRoute -Path "/helloworld" -ScriptBlock {
    param($request,$response);
    
    $json = @{ wow = "hey" }

    $response.Json((ConvertTo-Json $json));
}
```
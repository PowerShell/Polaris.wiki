Sets the status code for the response.

Example:

```PowerShell
New-GetRoute -Path "/helloworld" -ScriptBlock {
    param($request,$response);
    
    $response.SetStatusCode(404);
    
    $response.Send("Not Found");
}
```
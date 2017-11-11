Sets the status code for the response.

Example:

```PowerShell
New-GetRoute -Path "/helloworld" -ScriptBlock {
    $response.SetStatusCode(404);
    
    $response.Send("Not Found");
}
```
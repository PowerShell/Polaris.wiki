Sets the content of the response.

This does not modify the StatusCode or ContentType. If these aren't set, the defaults will be used:

ContentType: "text/plain"
StatusCode: 200

Example:

```PowerShell
New-GetRoute -Path "/helloworld" -ScriptBlock {
    param($request,$response);

    $response.Send('Hello World!');
}
```
Get the query parameters of a request.

Example:

```powershell
New-WebRoute -Path "/hellome" -Method "GET" -ScriptBlock {
    param($request,$response);
    if ($request.QueryParameters['name']) {
        $response.Send('Hello ' + $request.QueryParameters['name']);
    } else {
        $response.Send('Hello World');
    }
}
```

```powershell
PS > Invoke-RestMethod -Uri http://localhost:8082/hellome?name=PowerShell
Hello PowerShell
```
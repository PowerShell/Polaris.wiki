#### NAME

```PowerShell
New-WebRoute
```

#### SYNOPSIS

Adds a new HTTP Route

#### SYNTAX
    
```PowerShell
New-WebRoute [[-Path] <Object>] [[-Method] <Object>] [[-ScriptBlock] <Object>] [[-ScriptPath] <Object>] [<CommonParameters>]
```

#### DESCRIPTION
    
This cmdlet defines an HTTP route that your server will listen for.

#### PARAMETERS

* Path: The HTTP Route/Path/endpoint that you call to trigger this script
* Method: The HTTP Verb/Method for this request
* ScriptBlock: A script block that will be triggered when this HTTP Route/Path/endpoint has been called
* ScriptPath: A path to a script that will be triggered when this HTTP Route/Path/endpoint has been called
* CommonParameters

#### EXAMPLE

```PowerShell
# Using a script block
New-WebRoute -Path "/helloworld" -Method "GET" -ScriptBlock {
param($request,$response);
    $response.Send('Hello World');
}

# Using a script path
New-WebRoute -Path "/helloworld" -Method "GET" -ScriptPath ./example.ps1
```
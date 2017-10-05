#### NAME

```PowerShell
New-DeleteRoute
```

#### SYNOPSIS

Adds a new Route with HTTP Method "DELETE"

#### SYNTAX

```PowerShell
New-DeleteRoute [[-Path] <Object>] [[-ScriptBlock] <Object>] [[-ScriptPath] <Object>] [<CommonParameters>]
```

#### DESCRIPTION

A shorthand version of doing `New-WebRoute -Method "DELETE"`


#### PARAMETERS

* Path <Object>: The HTTP Route/Path/endpoint that you call to trigger this script
* ScriptBlock <Object>: A script block that will be triggered when this HTTP Route/Path/endpoint has been called
* ScriptPath <Object>: A path to a script that will be triggered when this HTTP Route/Path/endpoint has been called
* CommonParameters

#### EXAMPLES

```PowerShell
# Using a script block
New-DeleteRoute -Path "/helloworld" -ScriptBlock {
param($request,$response);
   $response.Send('Hello World');
}

# Using a script path
New-DeleteRoute -Path "/helloworld" -ScriptPath ./example.ps1
```
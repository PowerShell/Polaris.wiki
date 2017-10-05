#### NAME

```PowerShell    
Stop-Polaris
```

#### SYNOPSIS
    
Stops the web server.

#### SYNTAX
    
```PowerShell
Stop-Polaris [[-ServerContext] <Object>] [<CommonParameters>]
```

#### DESCRIPTION
    
Stops the web server.

#### PARAMETERS

* ServerContext: (Optional) The server that you wish to stop. Defaults to the global instance.
* CommonParameters

#### EXAMPLE

```PowerShell
$app = Start-Polaris

Stop-Polaris

Stop-Polaris -ServerContext $app
```
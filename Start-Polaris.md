#### NAME

```PowerShell
Start-Polaris
```

#### SYNOPSIS
    
Starts the web server.

#### SYNTAX
    
```PowerShell
Start-Polaris [[-Port] <Object>] [[-MinRunspaces] <Object>] [[-MaxRunspaces] <Object>] [<CommonParameters>]
```

#### DESCRIPTION
    
Starts the web server.

#### PARAMETERS

* Port: (Optional) The port you want the web server to run on. Defaults to 8080.
* MinRunspaces: (Optional) The minimum number of runspaces you want to be running. Used for parallelized execution. Defaults to 1.
* MaxRunspaces: (Optional) The maximum number of runspaces you want to be running. Used for parallelized execution. Defaults to 1.
* CommonParameters

#### EXAMPLE

```PowerShell
Start-Polaris

Start-Polaris -Port 8081

Start-Polaris -Port 8081 -MaxRunspaces 5
```
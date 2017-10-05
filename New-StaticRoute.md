#### NAME

```PowerShell
New-StaticRoute
```

#### SYNOPSIS

Defines routes to serve a folder a specified endpoint


#### SYNTAX

```PowerShell
New-StaticRoute [[-RoutePath] <Object>] [[-FolderPath] <Object>] [<CommonParameters>]
```

#### DESCRIPTION

Defines routes to serve a folder a specified endpoint. Perfect for static websites.

#### PARAMETERS

* RoutePath: The endpoint you want to be the base of your static routes. Defaults to `/`
* FolderPath: The folder you wish to serve statically
* CommonParameters

#### EXAMPLE
```PowerShell
# Content in ./public served at /
New-StaticRoute -FolderPath ./public

# Content in ./public served at /static
New-StaticRoute -FolderPath ./public -RoutePath "/static"
```
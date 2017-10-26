# Get-RouteMiddleware

## SYNOPSIS
Get the route middlewares.

## SYNTAX

```
Get-RouteMiddleware [[-Name] <String>]
```

## DESCRIPTION
Get the route middlewares.
You can optionally specify a name for a filter.

## EXAMPLES

```
Get-RouteMiddleware

Get-RouteMiddleware -Name JsonBodyParser
```
## PARAMETERS

### -Name
(Optional) The specific middleware you're looking for.
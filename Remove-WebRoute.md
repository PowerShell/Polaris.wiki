# Remove-WebRoute

## SYNOPSIS
Removes the web route.

## SYNTAX

```
Remove-WebRoute [-Path] <String> [-Method] <String>
```

## DESCRIPTION
Removes the web route with the specified path and method.

## EXAMPLES
```
Remove-WebRoute -Path /out -Method PUT
```

## PARAMETERS

### -Path
The path of the route you want to remove.

### -Method
The method of the route you want to remove.
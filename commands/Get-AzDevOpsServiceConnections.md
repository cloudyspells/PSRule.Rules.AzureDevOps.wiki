# Get-AzDevOpsServiceConnections

## SYNOPSIS
Get all Azure Resource Manager service connections from Azure DevOps project

## SYNTAX

```
Get-AzDevOpsServiceConnections -PAT <String> [-TokenType <String>] -Organization <String> -Project <String>
 [<CommonParameters>]
```

## DESCRIPTION
Get all Azure Resource Manager service connections from Azure DevOps project using Azure DevOps Rest API

## EXAMPLES

### EXAMPLE 1
```
Get-AzDevOpsServiceConnections -PAT $PAT -Organization $Organization -Project $Project
```

## PARAMETERS

### -PAT
Personal Access Token (PAT) for Azure DevOps

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -TokenType
Token type for Azure DevOps (FullAccess, FineGrained, ReadOnly)

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: FullAccess
Accept pipeline input: False
Accept wildcard characters: False
```

### -Organization
Organization name for Azure DevOps

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Project
Project name for Azure DevOps

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES

## RELATED LINKS

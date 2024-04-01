# Get-AzDevOpsGroups

## SYNOPSIS
Get a list of groups from Azure DevOps

## SYNTAX

```
Get-AzDevOpsGroups [-Project] <String> [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
Get a list of groups from Azure DevOps for the specified organization and project using the Azure DevOps Rest API

## EXAMPLES

### EXAMPLE 1
```
Get-AzDevOpsGroups -Project 'MyProject'
```

## PARAMETERS

### -Project
The name of the project to get groups for

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -ProgressAction
{{ Fill ProgressAction Description }}

```yaml
Type: ActionPreference
Parameter Sets: (All)
Aliases: proga

Required: False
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
This function requires a connection to Azure DevOps.
See Connect-AzDevOps for more information.

## RELATED LINKS

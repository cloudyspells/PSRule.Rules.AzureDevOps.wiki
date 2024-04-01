# Get-AzDevOpsGroupDetails

## SYNOPSIS
Get details for a group from Azure DevOps

## SYNTAX

```
Get-AzDevOpsGroupDetails [-Group] <Object> [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
Get details for a group from Azure DevOps for the specified group object using the Azure DevOps Rest API

## EXAMPLES

### EXAMPLE 1
```
$group = (Get-AzDevOpsGroups -Project 'MyProject')[0]
Get-AzDevOpsGroupDetails -Group $group
```

## PARAMETERS

### -Group
The group object to get details for

```yaml
Type: Object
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

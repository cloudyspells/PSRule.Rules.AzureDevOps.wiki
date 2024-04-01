# Get-AzDevOpsVariableGroupAcls

## SYNOPSIS
Get Acls for a variable group from Azure DevOps.

## SYNTAX

```
Get-AzDevOpsVariableGroupAcls [-ProjectId] <String> [-VariableGroupId] <String>
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
Get Acls for a variable group from Azure DevOps using the REST API.

## EXAMPLES

### EXAMPLE 1
```
Get-AzDevOpsVariableGroupAcls -ProjectId 'myproject' -VariableGroupId 1
```

## PARAMETERS

### -ProjectId
The id of the Azure DevOps project.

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

### -VariableGroupId
The id of the Azure DevOps variable group.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 2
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

## RELATED LINKS

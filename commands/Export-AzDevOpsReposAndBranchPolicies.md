# Export-AzDevOpsReposAndBranchPolicies

## SYNOPSIS
Get and export all Azure DevOps repos in a project with default, main and master branches and branch policies and export to JSON with 1 file per repo

## SYNTAX

### JsonFile
```
Export-AzDevOpsReposAndBranchPolicies -Project <String> [-OutputPath <String>]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

### PassThru
```
Export-AzDevOpsReposAndBranchPolicies -Project <String> [-PassThru] [-ProgressAction <ActionPreference>]
 [<CommonParameters>]
```

## DESCRIPTION
Get and export all Azure DevOps repos in a project with default, main and master branches and branch policies and export to JSON using Azure DevOps Rest API and this modules functions

## EXAMPLES

### EXAMPLE 1
```
Export-AzDevOpsReposAndBranchPolicies -Project $Project -OutputPath $OutputPath
```

## PARAMETERS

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

### -OutputPath
Output path for JSON file

```yaml
Type: String
Parameter Sets: JsonFile
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru
Return the exported repos as objects to the pipeline instead of writing to a file

```yaml
Type: SwitchParameter
Parameter Sets: PassThru
Aliases:

Required: False
Position: Named
Default value: False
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
This function returns an empty object if no branch policy is found for the branch

## RELATED LINKS

C# Definition:
```cs
public class CalloutConstantByNeedDef : Def
{
    public NeedDef needDef;
    public float needLevel;
    public bool aboveLevel;
    public string name;
    public string value;
}
```

Example XML Constant:
```xml
<CalloutsExpanded.CalloutConstantByNeedDef>
    <defName>CalloutsExpanded_Unhappy</defName>
    <needDef>Mood</needDef>
    <needLevel>0.5</needLevel>
    <aboveLevel>false</aboveLevel>
    <name>UNHAPPY</name>
    <value>true</value>
</CalloutsExpanded.CalloutConstantByNeedDef>
```

Example Patch:
```xml
<Operation Class="PatchOperationAdd">
    <xpath>Defs/RulePackDef[defName="CM_Callouts_RulePack_Drafted"]/rulePack/rulesStrings</xpath>
    <value>
        <li>rule(UNHAPPY==true)->Ooh, i need a pint.</li>
    </value>
</Operation>
```
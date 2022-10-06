C# Definition:
```cs
public class CalloutConstantByHediffDef : Def
{
    public List<HediffDef> hediffDefs = new List<HediffDef>();
    public string name;
    public string value;
}
```

Example XML Constant:
```xml
<CalloutsExpanded.CalloutConstantByHediffDef> <!-- Adds an extra constant that's true or false based on HediffDefs of the Pawn calling out -->
    <defName>CalloutsExpanded_Mechanites</defName>
    <hediffDefs>
        <li>Scaria</li>
    </hediffDefs>
    <name>SCARIA</name>
    <value>true</value>
</CalloutsExpanded.CalloutConstantByHediffDef>
```

Example Patch:
```xml
<Operation Class="PatchOperationAdd">
    <xpath>Defs/RulePackDef[defName="CM_Callouts_RulePack_Melee_Attack"]/rulePack/rulesStrings</xpath>
    <value>
        <li>rule(SCARIA==true,p=100)->FLESH, FLESH, FREE FLEEEEESH</li>
    </value>
</Operation>
```
```cs
public class CalloutConstantByHediffStage : Def
{
    public List<HediffAndStage> hediffsAndStages = new List<HediffAndStage> ();
    public string name;
    public string value;
}
public class HediffAndStage
{
    public HediffDef hediffDef;
    public int stage;
}
```

```xml
<CalloutsExpanded.CalloutConstantByHediffStage>
    <defName>CalloutsExpanded_ExtremeInfection</defName>
    <hediffsAndStages>
        <li>
            <hediffDef>WoundInfection</hediffDef>
            <stage>2</stage>
        </li>
        <li>
            <hediffDef>WoundInfection</hediffDef>
            <stage>3</stage>
        </li>
    </hediffsAndStages>
    <name>EXTREMEINFECTION</name>
    <value>true</value>
</CalloutsExpanded.CalloutConstantByHediffStage>
```
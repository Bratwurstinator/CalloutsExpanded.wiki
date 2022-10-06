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
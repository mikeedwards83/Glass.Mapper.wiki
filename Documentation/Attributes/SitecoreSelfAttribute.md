Maps the current item being mapped to a property on the model. 

The return type for the property must be another Glass model or a Sitecore item.

```
public class MyModel{

    [SitecoreSelf]
    public virtual MyOtherModel Self { get; set; }

}
```

## Properties

| Name | Type | Description |
| --- | --- | --- | 
| EnforceTemplate | [SitecoreEnforceTemplate](SitecoreEnforceTemplate) | Used to enforce template checks when mapping the parent Sitecore items. The template ID is either determined by the template ID defined on the attribute or the template ID of the target model type. |
| TemplateId | string | The ID of the template to use for Template enforcement. |
Used to control how the current Sitecore items parent item is mapped to the model.

The return type for the property must be another Glass model or a Sitecore item.


```
public class MyModel{

    [SitecoreParent]
    public virtual MyOtherModel Parent { get; set; }

}
```

## Properties

| Name | Type | Description |
| --- | --- | --- | 
| EnforceTemplate | [SitecoreEnforceTemplate](SitecoreEnforceTemplate) | Used to enforce template checks when mapping the parent Sitecore items. The template ID is either determined by the template ID defined on the attribute or the template ID of the target model type. |
| TemplateId | string | The ID of the template to use for Template enforcement. |
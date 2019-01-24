Allows the results of Sitecore queries to be mapped to a property. Sitecore query supports both single and multiple item return types.

The property must be one of the following return types:

* IEnumerable<> where the generic argument is the type of  model to return.
* The type of the model to map the item to.

```
public class MyModel{

    [SitecoreQuery("/*[@name='test']")]
    public virtual MyOtherModel  SingleQuery { get; set; }  

     [SitecoreQuery("/*[@name='test']")]
    public virtual IEnumerable<MyOtherModel>  MultiQuery { get; set; }  
}

```

## Properties

| Name | Type | Description |
| --- | --- | --- | 
| EnforceTemplate | [SitecoreEnforceTemplate](SitecoreEnforceTemplate) | Used to enforce template checks when mapping Sitecore items. The template ID is either determined by the template ID defined on the attribute or the template ID of the target model type. |
| TemplateId | string | The ID of the template to use for Template enforcement. |
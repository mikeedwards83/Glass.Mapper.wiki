Controls how Sitecore Linked items are mapped to a property on a model.

Linked items are items that have a connection to another item via the Links table.

The proeprty return type must be of type **IEnumerable<>**. The generic argument specifies the return type Sitecore items will be mapped to.


```
public class MyModel{

    [SitecoreLinked(Option = SitecoreLinkedOptions.All)]
    public virtual IEnumerable<MyOtherModel> Items { get; set; }

}
```

## Properties

| Name | Type | Description |
| --- | --- | --- | 
| Option | SitecoreLinkedOptions | The type of linked item to return.  _Required_ |
| EnforceTemplate | [SitecoreEnforceTemplate](SitecoreEnforceTemplate) | Used to enforce template checks when mapping linked Sitecore items. The template ID is either determined by the template ID defined on the attribute or the template ID of the target model type. |
| TemplateId | string | The ID of the template to use for Template enforcement. |
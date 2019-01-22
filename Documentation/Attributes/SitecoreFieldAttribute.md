Controls how Sitecore field are mapped to a property.

```
public class MyModel{

    [SitecoreField]
    public virtual string MyField { get; set; }

}
```


## Properties

| Name | Type | Description |
| --- | --- | --- | 
| FieldName | string | The name of the Sitecore field to import. |
| FieldId | string | The ID of the filed to import. If the field ID and name are specified then the field ID is used.
| Setting | SitecoreFieldSettings | Used to control how field data is mapped. |  
| MediaUrlOptions | SitecoreMediaUrlOptions | Controls how media URLs are generated when mapping Glass.Mapper.Sc.Fields.Image properties. |
| UrlOptions | SitecoreUrlOptions | ontrols how URLs are generated when mapping Glass.Mapper.Sc.Fields.Link properties. |


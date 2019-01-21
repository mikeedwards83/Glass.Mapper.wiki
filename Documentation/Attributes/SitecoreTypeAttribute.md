The SitecoreTypeAttrbute can be added to a class or interface to indicate to Glass.Mapper.Sc that the current type can be used for mapping.

```
[SitecoreType]
public class MyModel{

}
```
## Properties

| Name | Type | Description |
| --- | --- | --- |
| TemplateId  | string | The ID of the template to use when creating an item using this model. |
| Branch ID | string | The ID of the branch to use when creating an item using this model. |
| EnforceTemplate  |  SitecoreEnforceTemplate | Indiciates if templates check should happen when creating a model using the value specified by the TemplateId.
| Cache | Cache | Indicates if the model should be cached after creation. |


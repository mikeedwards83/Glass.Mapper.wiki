Controls how the Sitecore item ID is mapped to a property on a model.

The property must be one of the following return types:

* Guid
* Sitecore.Data.ID

```
public class MyModel{

    [SitecoreId]
    public virtual Guid id { get; set; }

}
```

## Properties

| Name | Type | Description |
| --- | --- | --- | 
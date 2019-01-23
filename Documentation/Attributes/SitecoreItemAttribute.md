Controls how Sitecore item being mapped is mapped to a property on a model.

The property must be one of the following return types:

* Sitecore.Data.Items.Item

```
public class MyModel{

    [SitecoreItem]
    public virtual Item Item { get; set; }

}
```

## Properties

| Name | Type | Description |
| --- | --- | --- | 
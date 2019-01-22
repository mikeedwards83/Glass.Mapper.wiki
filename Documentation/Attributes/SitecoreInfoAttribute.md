Controls how Sitecore item meta-data is mapped to properties on a model.

```
public class MyModel{

    [SitecoreInfo(Type=SitecoreInfoType.Url)]
    public virtual string Url { get; set; }

}
```

## Properties

| Name | Type | Description |
| --- | --- | --- | 
| Type | SitecoreInfoType | Determines which type of metadata to map to the property. |
| UrlOptions | SitecoreInfoUrlOptions | Controls how URLs are generated when Type is set to SitecoreInfoUrlOptions.Url. |
| MediaUrlOptions | SitecoreInfoMediaUrlOptions | Controls how URLs are generated when Type is set to SitecoreInfoMediaUrlOptions.MediaUrl. | 
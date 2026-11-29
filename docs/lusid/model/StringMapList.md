# com.finbourne.sdk.services.lusid.model.StringMapList
classname StringMapList

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**referenceListType** | **String** | The reference list values. Available values: PortfolioGroupIdList, PortfolioIdList, AddressKeyList, StringList, InstrumentList, DecimalList, PropertyList, FundIdList, FilteredFundIdList, FilteredPortfolioIdList, StringMapList. | [default to String]
**values** | [**List&lt;StringMapPair&gt;**](StringMapPair.md) | The source-to-target string mappings in the list, returned in the order they were upserted. Each sourceValue must be unique (case-sensitive). | [default to List<StringMapPair>]

```java
import com.finbourne.sdk.services.lusid.model.StringMapList;
import java.util.*;
import java.lang.System;
import java.net.URI;

List<StringMapPair> values = new List<StringMapPair>();


StringMapList stringMapListInstance = new StringMapList()
    .values(values);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)
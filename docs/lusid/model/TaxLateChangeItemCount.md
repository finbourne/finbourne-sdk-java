# com.finbourne.sdk.services.lusid.model.TaxLateChangeItemCount
classname TaxLateChangeItemCount

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**level** | **String** | The level of the tax records. Available values: ReturnLine, Provision, PoolRecord, Holding, DisposalMatch, Classification. | [default to String]
**added** | **Integer** | The number of items at this level known only as the records stand. | [default to Integer]
**removed** | **Integer** | The number of items at this level known only when the return was finalised. | [default to Integer]
**changed** | **Integer** | The number of items at this level whose figures differ. | [default to Integer]

```java
import com.finbourne.sdk.services.lusid.model.TaxLateChangeItemCount;
import java.util.*;
import java.lang.System;
import java.net.URI;

String level = "example level";
Integer added = new Integer("100.00");
Integer removed = new Integer("100.00");
Integer changed = new Integer("100.00");


TaxLateChangeItemCount taxLateChangeItemCountInstance = new TaxLateChangeItemCount()
    .level(level)
    .added(added)
    .removed(removed)
    .changed(changed);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)
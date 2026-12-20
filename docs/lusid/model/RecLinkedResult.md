# com.finbourne.sdk.services.lusid.model.RecLinkedResult
classname RecLinkedResult
A rec result of a different rec type whose items share an identifier with this result's items, the keys that  established the link, and the instance whose run established it. Links are symmetric: the linked result carries  one back with the same linkedInInstance.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **String** | The id of the linked result, as carried in that result&#39;s own id field, e.g. &#39;CashHolding-break-3&#39;. Unique within the linked result&#39;s own instance. | [default to String]
**recType** | **String** | The rec type of the linked result. Always differs from this result&#39;s rec type. Available values: Holding, CashHolding, Valuation, InputTransaction, OutputTransaction, SettlementActivity, External, Instrument, LegalEntity, Portfolio, CustomEntity, Person. | [default to String]
**linkedBy** | [**RecLinkedBy**](RecLinkedBy.md) |  | [default to RecLinkedBy]
**instance** | [**RecLinkedResultInstance**](RecLinkedResultInstance.md) |  | [default to RecLinkedResultInstance]
**linkedInInstance** | [**RecInstanceId**](RecInstanceId.md) |  | [default to RecInstanceId]

```java
import com.finbourne.sdk.services.lusid.model.RecLinkedResult;
import java.util.*;
import java.lang.System;
import java.net.URI;

String id = "example id";
String recType = "example recType";
RecLinkedBy linkedBy = new RecLinkedBy();
RecLinkedResultInstance instance = new RecLinkedResultInstance();
RecInstanceId linkedInInstance = new RecInstanceId();


RecLinkedResult recLinkedResultInstance = new RecLinkedResult()
    .id(id)
    .recType(recType)
    .linkedBy(linkedBy)
    .instance(instance)
    .linkedInInstance(linkedInInstance);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)
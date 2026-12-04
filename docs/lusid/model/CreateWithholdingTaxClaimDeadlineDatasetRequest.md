# com.finbourne.sdk.services.lusid.model.CreateWithholdingTaxClaimDeadlineDatasetRequest
classname CreateWithholdingTaxClaimDeadlineDatasetRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**scope** | **String** | The scope of the claim deadline dataset to create. | [default to String]
**code** | **String** | The code of the claim deadline dataset to create. Together with the scope this uniquely identifies the relational dataset definition that backs it. | [default to String]

```java
import com.finbourne.sdk.services.lusid.model.CreateWithholdingTaxClaimDeadlineDatasetRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

String scope = "example scope";
String code = "example code";


CreateWithholdingTaxClaimDeadlineDatasetRequest createWithholdingTaxClaimDeadlineDatasetRequestInstance = new CreateWithholdingTaxClaimDeadlineDatasetRequest()
    .scope(scope)
    .code(code);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)
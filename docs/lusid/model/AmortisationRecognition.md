# com.finbourne.sdk.services.lusid.model.AmortisationRecognition
classname AmortisationRecognition
The amortisation a holding recognised on a recognition date of its NAV type's schedule, one row per tax lot.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**recognitionDate** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**lots** | [**List&lt;RecognisedLotAmortisation&gt;**](RecognisedLotAmortisation.md) |  | [optional] [default to List<RecognisedLotAmortisation>]

```java
import com.finbourne.sdk.services.lusid.model.AmortisationRecognition;
import java.util.*;
import java.lang.System;
import java.net.URI;

OffsetDateTime recognitionDate = OffsetDateTime.now();
@javax.annotation.Nullable List<RecognisedLotAmortisation> lots = new List<RecognisedLotAmortisation>();


AmortisationRecognition amortisationRecognitionInstance = new AmortisationRecognition()
    .recognitionDate(recognitionDate)
    .lots(lots);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)
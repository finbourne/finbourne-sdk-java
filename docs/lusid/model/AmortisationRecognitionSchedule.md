# com.finbourne.sdk.services.lusid.model.AmortisationRecognitionSchedule
classname AmortisationRecognitionSchedule
The points at which a portfolio recognises the amortisation its holdings accrue. Between two of them a holding  keeps the amortised cost of the last one, and what it has accrued since is reported as unrecognised. A disposal  recognises what the units disposed of had accrued. A schedule applies from the effective date it is set at, and  a later change leaves the recognition dates before it as they were.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**frequency** | **String** | Available values: Continuous, Daily, Weekly, Fortnightly, Monthly, Quarterly, SemiAnnual, Annual, DisposalOnly. | [optional] [default to String]
**referenceDay** | **String** | Available values: Sunday, Monday, Tuesday, Wednesday, Thursday, Friday, Saturday. | [optional] [default to String]
**yearEndMonth** | **Integer** |  | [optional] [default to Integer]

```java
import com.finbourne.sdk.services.lusid.model.AmortisationRecognitionSchedule;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable String frequency = "example frequency";
@javax.annotation.Nullable String referenceDay = "example referenceDay";
@javax.annotation.Nullable Integer yearEndMonth = new Integer("100.00");


AmortisationRecognitionSchedule amortisationRecognitionScheduleInstance = new AmortisationRecognitionSchedule()
    .frequency(frequency)
    .referenceDay(referenceDay)
    .yearEndMonth(yearEndMonth);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)
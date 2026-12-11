# com.finbourne.sdk.services.horizon.model.PartialInstrumentCountsResponse
classname PartialInstrumentCountsResponse
How many partial instruments a BlackRock Aladdin run detected, and how many of them the end-of-run resolution pass resolved, failed to resolve, or has still to process.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**runId** | **String** | The run these counts belong to, as returned by the execute endpoint. | [default to String]
**detected** | **Integer** | Every partial instrument the run queued for resolution: the sum of the other three counts. | [default to Integer]
**resolved** | **Integer** | Partial instruments the resolution pass replaced with the full instrument. | [default to Integer]
**failed** | **Integer** | Partial instruments the resolution pass could not resolve. | [default to Integer]
**pending** | **Integer** | Partial instruments the resolution pass has not processed yet. | [default to Integer]
**resolutionEnabled** | **Boolean** | Whether the instance had partial instrument resolution switched on when the run started. When it was off, nothing is queued, so zero counts do not mean the file had no partial instruments. | [default to Boolean]

```java
import com.finbourne.sdk.services.horizon.model.PartialInstrumentCountsResponse;
import java.util.*;
import java.lang.System;
import java.net.URI;

String runId = "example runId";
Integer detected = new Integer("100.00");
Integer resolved = new Integer("100.00");
Integer failed = new Integer("100.00");
Integer pending = new Integer("100.00");
Boolean resolutionEnabled = true;


PartialInstrumentCountsResponse partialInstrumentCountsResponseInstance = new PartialInstrumentCountsResponse()
    .runId(runId)
    .detected(detected)
    .resolved(resolved)
    .failed(failed)
    .pending(pending)
    .resolutionEnabled(resolutionEnabled);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)
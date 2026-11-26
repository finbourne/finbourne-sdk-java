# com.finbourne.sdk.services.lusid.model.AllocationMapException
classname AllocationMapException
A departure from the default participation of an Allocation Map for one investor record or one of its register lines.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**investorRecordId** | **String** | The investor record the exception applies to. | [default to String]
**treatment** | **String** | What the exception does. Excluded removes the investor record from every allocation; FixedPercentage gives it participationPercent of each event off the top, before the remainder is shared pro rata between the other participants. Available values: Excluded, FixedPercentage. | [default to String]
**participationPercent** | **java.math.BigDecimal** | For a FixedPercentage exception, the fixed share as a fraction in the range (0, 1]. Not allowed on an Excluded exception. The fixed shares of all exceptions may not sum to more than 1. | [optional] [default to java.math.BigDecimal]
**reason** | **String** | Why the exception exists, for example a side letter or regulatory restriction. Required. | [default to String]
**effectiveFrom** | [**OffsetDateTime**](OffsetDateTime.md) | The datetime from which the exception is in force. Defaults to always if not specified. | [optional] [default to OffsetDateTime]
**commitmentLineId** | **String** | The register line of the investor record the exception applies to, when it applies to one line rather than the record as a whole. The record&#39;s other lines take part as usual: an Excluded line&#39;s basis leaves the event&#39;s basis total, and a FixedPercentage line takes its fixed share off the top. Optional. | [optional] [default to String]

```java
import com.finbourne.sdk.services.lusid.model.AllocationMapException;
import java.util.*;
import java.lang.System;
import java.net.URI;

String investorRecordId = "example investorRecordId";
String treatment = "example treatment";
@javax.annotation.Nullable java.math.BigDecimal participationPercent = new java.math.BigDecimal("100.00");
String reason = "example reason";
@javax.annotation.Nullable OffsetDateTime effectiveFrom = OffsetDateTime.now();
@javax.annotation.Nullable String commitmentLineId = "example commitmentLineId";


AllocationMapException allocationMapExceptionInstance = new AllocationMapException()
    .investorRecordId(investorRecordId)
    .treatment(treatment)
    .participationPercent(participationPercent)
    .reason(reason)
    .effectiveFrom(effectiveFrom)
    .commitmentLineId(commitmentLineId);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)
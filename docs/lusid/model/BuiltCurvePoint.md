# com.finbourne.sdk.services.lusid.model.BuiltCurvePoint
classname BuiltCurvePoint
The values of a built curve at one date.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date** | [**OffsetDateTime**](OffsetDateTime.md) | The date of the point. | [optional] [default to OffsetDateTime]
**tenor** | **String** | The tenor from the curve&#39;s base date, when the point was asked for as a tenor. | [optional] [default to String]
**isNode** | **Boolean** | True for one of the curve&#39;s own nodes: the date of one of the inputs it was built from.  False for a point that was asked for. | [optional] [default to Boolean]
**values** | **Map&lt;String, java.math.BigDecimal&gt;** | The values at the point, by name. Which names are present depends on the curve family.  Absent when the point could not be read. | [optional] [default to Map<String, java.math.BigDecimal>]
**failure** | **String** | Why the point could not be read, for example a point beyond the last node of a curve whose extrapolation  is None. The other points are unaffected. | [optional] [default to String]

```java
import com.finbourne.sdk.services.lusid.model.BuiltCurvePoint;
import java.util.*;
import java.lang.System;
import java.net.URI;

OffsetDateTime date = OffsetDateTime.now();
@javax.annotation.Nullable String tenor = "example tenor";
Boolean isNode = true;
@javax.annotation.Nullable Map<String, java.math.BigDecimal> values = new Map<String, java.math.BigDecimal>();
@javax.annotation.Nullable String failure = "example failure";


BuiltCurvePoint builtCurvePointInstance = new BuiltCurvePoint()
    .date(date)
    .tenor(tenor)
    .isNode(isNode)
    .values(values)
    .failure(failure);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)
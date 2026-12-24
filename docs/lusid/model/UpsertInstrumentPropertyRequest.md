# com.finbourne.sdk.services.lusid.model.UpsertInstrumentPropertyRequest
classname UpsertInstrumentPropertyRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**identifierType** | **String** | The unique identifier type to search for the instrument, for example &#39;Figi&#39;. | [default to String]
**identifier** | **String** | A value of that type to identify the instrument to upsert properties for, for example &#39;BBG000BLNNV0&#39;. | [default to String]
**properties** | [**List&lt;Property&gt;**](Property.md) | A set of instrument properties and associated values to store for the instrument. Each property must be from the &#39;Instrument&#39; domain. | [optional] [default to List<Property>]
**propertiesPattern** | **String** | How the properties are applied. &#39;IndividualProperties&#39; (the default) upserts each property on its own. &#39;TimeSeriesReplace&#39; treats the properties as the points of one time-variant property&#39;s time series: each point needs an effectiveFrom and no effectiveUntil, holds until the next point, and a point with no value leaves a gap. The points replace the property&#39;s timeline from the first point onwards, and the key must not appear in any other item for the same instrument. Available values: IndividualProperties, TimeSeriesReplace. | [optional] [default to String]

```java
import com.finbourne.sdk.services.lusid.model.UpsertInstrumentPropertyRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

String identifierType = "example identifierType";
String identifier = "example identifier";
@javax.annotation.Nullable List<Property> properties = new List<Property>();
@javax.annotation.Nullable String propertiesPattern = "example propertiesPattern";


UpsertInstrumentPropertyRequest upsertInstrumentPropertyRequestInstance = new UpsertInstrumentPropertyRequest()
    .identifierType(identifierType)
    .identifier(identifier)
    .properties(properties)
    .propertiesPattern(propertiesPattern);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)
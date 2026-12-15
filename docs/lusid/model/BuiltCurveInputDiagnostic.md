# com.finbourne.sdk.services.lusid.model.BuiltCurveInputDiagnostic
classname BuiltCurveInputDiagnostic
How well a built curve reproduces one of the instruments it was built from.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**input** | **String** | The input instrument, by type and maturity. | [optional] [default to String]
**maturity** | [**OffsetDateTime**](OffsetDateTime.md) | The maturity of the input instrument. | [optional] [default to OffsetDateTime]
**quote** | **java.math.BigDecimal** | The quote given for the instrument. | [optional] [default to java.math.BigDecimal]
**builtValue** | **java.math.BigDecimal** | The value the built curve gives the instrument, on the same terms as the quote. | [optional] [default to java.math.BigDecimal]
**difference** | **java.math.BigDecimal** | The built value less the quote. | [optional] [default to java.math.BigDecimal]

```java
import com.finbourne.sdk.services.lusid.model.BuiltCurveInputDiagnostic;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable String input = "example input";
OffsetDateTime maturity = OffsetDateTime.now();
java.math.BigDecimal quote = new java.math.BigDecimal("100.00");
java.math.BigDecimal builtValue = new java.math.BigDecimal("100.00");
java.math.BigDecimal difference = new java.math.BigDecimal("100.00");


BuiltCurveInputDiagnostic builtCurveInputDiagnosticInstance = new BuiltCurveInputDiagnostic()
    .input(input)
    .maturity(maturity)
    .quote(quote)
    .builtValue(builtValue)
    .difference(difference);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)
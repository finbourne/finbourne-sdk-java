# com.finbourne.sdk.services.lusid.model.TaxChangeField
classname TaxChangeField

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **String** | The name of the figure, for example Units, Cost, IndexedCost, ChargeableGain, Amount, ProvisionAmount, Status or Leaf. | [default to String]
**before** | **java.math.BigDecimal** | The figure at fromAsAt, where it is a number. Absent when the item was not known at fromAsAt. | [optional] [default to java.math.BigDecimal]
**after** | **java.math.BigDecimal** | The figure at toAsAt, where it is a number. Absent when the item was not known at toAsAt. | [optional] [default to java.math.BigDecimal]
**beforeText** | **String** | The figure at fromAsAt, where it is not a number. Absent when the item was not known at fromAsAt. | [optional] [default to String]
**afterText** | **String** | The figure at toAsAt, where it is not a number. Absent when the item was not known at toAsAt. | [optional] [default to String]
**changed** | **Boolean** | Whether the figure differs between the two as-at times. | [default to Boolean]

```java
import com.finbourne.sdk.services.lusid.model.TaxChangeField;
import java.util.*;
import java.lang.System;
import java.net.URI;

String name = "example name";
@javax.annotation.Nullable java.math.BigDecimal before = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable java.math.BigDecimal after = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable String beforeText = "example beforeText";
@javax.annotation.Nullable String afterText = "example afterText";
Boolean changed = true;


TaxChangeField taxChangeFieldInstance = new TaxChangeField()
    .name(name)
    .before(before)
    .after(after)
    .beforeText(beforeText)
    .afterText(afterText)
    .changed(changed);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)
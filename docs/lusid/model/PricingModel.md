# com.finbourne.sdk.services.lusid.model.PricingModel
classname PricingModel

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**PricingModel** | [**String**](.md) | **** | [default to String]

```java
import com.finbourne.sdk.services.lusid.model.PricingModel;
import java.util.*;
import java.lang.System;
import java.net.URI;

// Example usage of PricingModel:
PricingModel method = PricingModel.SIMPLE_STATIC;
PricingModel method = PricingModel.DISCOUNTING;
PricingModel method = PricingModel.VENDOR_DEFAULT;
PricingModel method = PricingModel.BLACK_SCHOLES;
PricingModel method = PricingModel.CONSTANT_TIME_VALUE_OF_MONEY;
PricingModel method = PricingModel.BACHELIER;
PricingModel method = PricingModel.FORWARD_WITH_POINTS;
PricingModel method = PricingModel.FORWARD_WITH_POINTS_UNDISCOUNTED;
PricingModel method = PricingModel.FORWARD_SPECIFIED_RATE;
PricingModel method = PricingModel.FORWARD_SPECIFIED_RATE_UNDISCOUNTED;
PricingModel method = PricingModel.INDEX_NAV;
PricingModel method = PricingModel.INDEX_PRICE;
PricingModel method = PricingModel.INLINED_INDEX;
PricingModel method = PricingModel.FORWARD_FROM_CURVE;
PricingModel method = PricingModel.FORWARD_FROM_CURVE_UNDISCOUNTED;
PricingModel method = PricingModel.BLACK_SCHOLES_DIGITAL;
PricingModel method = PricingModel.BJERKSUND_STENSLAND1993;
PricingModel method = PricingModel.BOND_LOOKUP_PRICER;
PricingModel method = PricingModel.FLEXIBLE_LOAN_PRICER;
PricingModel method = PricingModel.CDS_LOOKUP_PRICER;
PricingModel method = PricingModel.LOAN_FACILITY_PRICER;
PricingModel method = PricingModel.OVERRIDE_ONLY_PRICER;
PricingModel method = PricingModel.FLEXIBLE_REPO_SIMPLE_PRICER;
PricingModel method = PricingModel.INFLATION_FORWARD;
PricingModel method = PricingModel.HULL_WHITE1_F;
PricingModel method = PricingModel.CAPITAL_INTEREST_PRICER;
PricingModel method = PricingModel.DISCOUNTED_FORWARD;
PricingModel method = PricingModel.ISDA_STANDARD_MODEL;
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)
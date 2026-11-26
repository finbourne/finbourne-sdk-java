# com.finbourne.sdk.services.lusid.model.CashAndSecurityOfferElection
classname CashAndSecurityOfferElection
Election for events that result in both cash and equity via a merger or acquisition

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cashOfferCurrency** | **String** | Currency of the cash offer | [default to String]
**cashOfferPrice** | **java.math.BigDecimal** | Price per share of the cash offer | [default to java.math.BigDecimal]
**costFactor** | **java.math.BigDecimal** | Optional. The fraction of cost that is transferred from the existing shares to the new shares. | [optional] [default to java.math.BigDecimal]
**electionKey** | **String** | Unique key associated to this election. | [default to String]
**isChosen** | **Boolean** | Is this the election that has been explicitly chosen from multiple options. | [optional] [default to Boolean]
**isDefault** | **Boolean** | Is this election automatically applied in the absence of an election having been made.  May only be true for one election if multiple are provided. | [optional] [default to Boolean]
**unitsRatio** | [**UnitsRatio**](UnitsRatio.md) |  | [default to UnitsRatio]
**consentFeePrice** | **java.math.BigDecimal** | Optional. The consent fee paid to holders who consent, on top of the exchange consideration. Quoted per 1,000 of face for bonds, using the current notional at the effective date of the event, and per unit for other instruments. Must be greater than 0. Required together with ConsentFeeCurrency, and only supported on an ExchangeOfferEvent. | [optional] [default to java.math.BigDecimal]
**consentFeeCurrency** | **String** | Optional. Currency of the consent fee. Required if a consent fee price is provided, and only supported on an ExchangeOfferEvent. | [optional] [default to String]
**paymentDate** | [**OffsetDateTime**](OffsetDateTime.md) | Optional. The date this option pays, for both its cash and its security. On MergerEvent,  RepurchaseOfferEvent and ExchangeOfferEvent it sets the settlement date of this option&#39;s transactions;  when omitted, the event-level date applies. Not supported on other events. | [optional] [default to OffsetDateTime]

```java
import com.finbourne.sdk.services.lusid.model.CashAndSecurityOfferElection;
import java.util.*;
import java.lang.System;
import java.net.URI;

String cashOfferCurrency = "example cashOfferCurrency";
java.math.BigDecimal cashOfferPrice = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable java.math.BigDecimal costFactor = new java.math.BigDecimal("100.00");
String electionKey = "example electionKey";
Boolean isChosen = true;
Boolean isDefault = true;
UnitsRatio unitsRatio = new UnitsRatio();
@javax.annotation.Nullable java.math.BigDecimal consentFeePrice = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable String consentFeeCurrency = "example consentFeeCurrency";
@javax.annotation.Nullable OffsetDateTime paymentDate = OffsetDateTime.now();


CashAndSecurityOfferElection cashAndSecurityOfferElectionInstance = new CashAndSecurityOfferElection()
    .cashOfferCurrency(cashOfferCurrency)
    .cashOfferPrice(cashOfferPrice)
    .costFactor(costFactor)
    .electionKey(electionKey)
    .isChosen(isChosen)
    .isDefault(isDefault)
    .unitsRatio(unitsRatio)
    .consentFeePrice(consentFeePrice)
    .consentFeeCurrency(consentFeeCurrency)
    .paymentDate(paymentDate);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)
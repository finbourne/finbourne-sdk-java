# com.finbourne.sdk.services.lusid.model.FundPartnerBalances
classname FundPartnerBalances
The capital balances of one register line, in the commitment currency, with what it paid outside the commitment in both currencies  and the cash it holds on account.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**committed** | **java.math.BigDecimal** | The committed capital. | [default to java.math.BigDecimal]
**uncalledCommitment** | **java.math.BigDecimal** | The commitment not yet called. | [default to java.math.BigDecimal]
**paidIn** | **java.math.BigDecimal** | The capital paid in. | [default to java.math.BigDecimal]
**returned** | **java.math.BigDecimal** | The capital returned. | [default to java.math.BigDecimal]
**recallable** | **java.math.BigDecimal** | The returned capital that may be recalled. | [default to java.math.BigDecimal]
**unfunded** | **java.math.BigDecimal** | The unfunded capital. | [default to java.math.BigDecimal]
**funded** | **java.math.BigDecimal** | The funded capital. | [default to java.math.BigDecimal]
**outstandingCalls** | **java.math.BigDecimal** | Capital called but not yet paid in, counting capital that was returned as recallable and has since been recalled. Omitted while a line that has had returned capital marked recallable has not been rebuilt with recalled capital as a balance, since the figure could then miss an unpaid recall. | [optional] [default to java.math.BigDecimal]
**callCredit** | **java.math.BigDecimal** | The credit an equalisation kept against the line&#39;s future calls, less what later calls have drawn on it: a liability to the partner, not capital, until a call applies it. Zero when the line holds none. | [optional] [default to java.math.BigDecimal]
**callsOutsideCommitment** | **java.math.BigDecimal** | The cumulative capital the partner has paid outside the commitment, in the commitment currency: the call components named outside it (by default equalisation interest and late-payment interest), counted when they are received. One total across every such component. It is neither paid-in capital nor a draw on the uncalled commitment, so it moves no other balance. Zero when the line has paid none. | [optional] [default to java.math.BigDecimal]
**callsOutsideCommitmentPortfolioCcy** | **java.math.BigDecimal** | The capital the partner has paid outside the commitment, in the base currency of the portfolio that holds the register line: each receipt at the rate it was booked at, never re-translated at a later rate. Zero when the line has paid none. | [optional] [default to java.math.BigDecimal]
**cashOnAccount** | **java.math.BigDecimal** | Cash a pre-funded partner has paid on account and not yet had drawn against a call or a Default, in the commitment currency: a liability to the partner, never capital, and not part of any balance above. Stays with the line when its interest is transferred, until it is withdrawn. Zero when the line holds none. | [optional] [default to java.math.BigDecimal]

```java
import com.finbourne.sdk.services.lusid.model.FundPartnerBalances;
import java.util.*;
import java.lang.System;
import java.net.URI;

java.math.BigDecimal committed = new java.math.BigDecimal("100.00");
java.math.BigDecimal uncalledCommitment = new java.math.BigDecimal("100.00");
java.math.BigDecimal paidIn = new java.math.BigDecimal("100.00");
java.math.BigDecimal returned = new java.math.BigDecimal("100.00");
java.math.BigDecimal recallable = new java.math.BigDecimal("100.00");
java.math.BigDecimal unfunded = new java.math.BigDecimal("100.00");
java.math.BigDecimal funded = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable java.math.BigDecimal outstandingCalls = new java.math.BigDecimal("100.00");
java.math.BigDecimal callCredit = new java.math.BigDecimal("100.00");
java.math.BigDecimal callsOutsideCommitment = new java.math.BigDecimal("100.00");
java.math.BigDecimal callsOutsideCommitmentPortfolioCcy = new java.math.BigDecimal("100.00");
java.math.BigDecimal cashOnAccount = new java.math.BigDecimal("100.00");


FundPartnerBalances fundPartnerBalancesInstance = new FundPartnerBalances()
    .committed(committed)
    .uncalledCommitment(uncalledCommitment)
    .paidIn(paidIn)
    .returned(returned)
    .recallable(recallable)
    .unfunded(unfunded)
    .funded(funded)
    .outstandingCalls(outstandingCalls)
    .callCredit(callCredit)
    .callsOutsideCommitment(callsOutsideCommitment)
    .callsOutsideCommitmentPortfolioCcy(callsOutsideCommitmentPortfolioCcy)
    .cashOnAccount(cashOnAccount);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)
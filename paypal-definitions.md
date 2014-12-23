[Back to home](Home.md) | [Back to paypal](paypal.md)

## Paypal defintions

NOTE this article (from 2011) <http://www.smashingmagazine.com/2011/09/05/getting-started-with-the-paypal-api/>
give defintions covering

* Express Checkout  
The premier PayPal service. Express Checkout allows you to receive payments without having a merchant account and without having to meet special requirements other than verifying your account (either via a bank account or a credit card). Previously, you could receive Express Checkout payments from PayPal users only, but PayPal has since added a credit-card option for non-PayPal users, making this service accessible to practically anyone with a major credit card. Note that the Express Checkout process occurs on PayPal’s platform and thus can never be fully integrated in your website’s experience.
* Direct Payment  
The Direct Payment method allows you to receive credit-card payments directly through an API call. This enables you to host the payment process on your website in full, which might make for a more complete shopping experience for your customers. The Direct Payment method has several variations that enable you to authorize a payment and complete it at a later date: the appropriately named Authorization and Capture methods. These variations are a part of the Website Payments Pro API, which is available only to US, Canadian and UK accounts.
* Recurring Payments  
This allows you to set up a recurring transaction (i.e. a subscription payment).
* Mass Payments  
This allows you to transfer money to multiple accounts at once.
* Adaptive Payments  
Here is another API for sending funds to multiple recipients, with some differences from the Mass Payments API. (Did I mention that the PayPal API is confusing and a bit redundant?)
 
*************

#### Paypal API
an interface to push changes to paypal and retrieve information,  
 e.g.
* cancel a subscription (If you want to initiate from your end)
    * Take the `subscriber ID` which would have been passed to you as part of the original  `PDT ` message? (and may have been updated by subsequent `IPN` messages ) - you could  perform action through paypal API

#### IPN's
    * system paypal use to  send messages to my server - I need to create a listener script and pay pal sends messages to it about billing events , users cancelling subscriptions etc.  
.  
#### PDT - `Payment data transfer`  
e.g. when a user clicks on a button you loaded into your website like `subscribe` or `buy now`  etc, they will be send to paypal website for card/payment processing, once paypal has processed them, paypal send them back to your website with a set of variables - which can be used to generate a screen e.g. confirmation payment success, how much was charged etc

## Difference between IPN and PDT seems to be that PDT happens *at the time of the payment itself* - IPN likely can contine into the future

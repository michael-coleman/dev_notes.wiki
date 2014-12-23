[Back to home](Home.md) | [Back to paypal](paypal.md)

## Paypal defintions


## Defintions: 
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

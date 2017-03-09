# KW-Chargify-API

Following methods available via API:

## Create Chargify Subscription
This method will subscribe a KW User to Chargify and will also create Payment Profile into Chargify. User should have to enter personal details (First name, Last name, email etc.)as well as Credit Card's detail.

```
url        : http://<domain:port>/api/v1/subscriptions
method     : POST
parameters :
    - user_first_name                 : required
    - user_last_name                  : required
    - user_email                      : required
    - payment_profile_first_name      : required
    - payment_profile_last_name       : required
    - card_number                     : required
    - card_expiration_month           : required
    - card_expiration_year            : required
    - payment_profile_cvv             : required
    - kw_uid                          : required
header     :
    - apiKey      : required
response   :
    - 200 OK
      
    - 202 Accepteed - client request require additional time to be completed, retry in 1 or 2 minutes.
```

## Cancel Chargify Subscription

```
url        : http://<domain:port>/api/v1/subscriptions/{subscription_id}
method     : DELETE
header     :
    - apiKey      : required
response   :
    - 200 OK
      
    - 202 Accepteed - client request require additional time to be completed, retry in 1 or 2 minutes.
```

## Charge From Customer

```
url        : http://<domain:port>/api/v1/subscriptions
method     : POST
parameters :
    - kw_id           : required
    - max_budget      : required
    - remarks         : required
    - payment_profile_first_name      : required
    - payment_profile_last_name       : required
    - card_number                     : required
    - card_expiration_month           : required
    - card_expiration_year            : required
    - payment_profile_cvv             : required
    - kw_uid                          : required
header     :
    - apiKey      : required
response   :
    - 200 OK
      
    - 202 Accepteed - client request require additional time to be completed, retry in 1 or 2 minutes.
```
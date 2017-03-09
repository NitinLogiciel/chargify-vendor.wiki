# KW-Chargify-API

Following methods available via API:

## Delete Payment Profile (or) Credit Card Detail

```
url        : http://<domain:port>/api/v1/card/delete/{card_id}
method     : DELETE
header     :
    - apiKey      : required
response   :
    - 200 OK
      
    - 202 Accepteed - client request require additional time to be completed, retry in 1 or 2 minutes.
```

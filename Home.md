# KW-API People service usage

Following methods available via API:

## Email lookup

Lookup using provided email email

```
url        : http://<domain:port>/v1/people/social/lookupEmail
method     : GET
parameters :
    - email       : required
header     :
    - apiKey      : required
response   :
    - 200 OK
      
    - 202 Accepteed - client request require additional time to be completed, retry in 1 or 2 minutes.
```
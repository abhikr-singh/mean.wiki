Welcome to the buyceps wiki!

# Introduction
buyceps.com e-commere site.

# Database schema
Database used: MongoDB
## Collections
### user

|Key|type|constraint|
|---|---|---|
|_id|string|unique|
|name|string|NA|
|email|string|unique|
|mobile|string|unique|
|password|string|unique|
|rofile_creation_date|string|NA|
|billing_address|string|unique|
|shipping_address|string|NA|
|login_time|string|NA|
|logout_time|string|NA|
|token|string|NA|
|otp|string|NA|
|otp_expire_time|date&time|NA|

### product
|Key|type|constraint|
|---|---|---|
|_id|string|unique|
|name|string|unique|
|title|string|NA|
|quantity|string|NA|
|description|string|NA|

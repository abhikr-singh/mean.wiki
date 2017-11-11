Welcome to the buyceps wiki!

# Introduction
buyceps.com e-commere site.

# Database schema
Database used: MongoDB
## Collections
### user

|Key|type|constraint|
|---|---|---|
|name|string|NA|
|user_id|string|unique|
|email|string|unique|
|mobile|string|unique|
|password|string|unique|
|rofile_creation_date|string|NA|
|billing_address|string|unique|
|shipping_address|string|NA|
|login_time|string|NA|
|logout_time|string|NA|


### user_session
|key|type|constraint|
|---|---|---|
|login_token|string|NA|
|otp_forget_password|string|NA|
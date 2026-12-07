# PharmaObservatory::ApiV1BaseApi

All URIs are relative to *https://pharmaobservatory.com*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**whoami**](ApiV1BaseApi.md#whoami) | **GET** /api/v1/whoami | whoami |


## whoami

> <Whoami200Response> whoami

whoami

### Examples

```ruby
require 'time'
require 'pharmaobservatory'
# setup authorization
PharmaObservatory.configure do |config|
  # Configure Bearer authorization (JWT): ApiBearerJwt
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PharmaObservatory::ApiV1BaseApi.new

begin
  # whoami
  result = api_instance.whoami
  p result
rescue PharmaObservatory::ApiError => e
  puts "Error when calling ApiV1BaseApi->whoami: #{e}"
end
```

#### Using the whoami_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Whoami200Response>, Integer, Hash)> whoami_with_http_info

```ruby
begin
  # whoami
  data, status_code, headers = api_instance.whoami_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Whoami200Response>
rescue PharmaObservatory::ApiError => e
  puts "Error when calling ApiV1BaseApi->whoami_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**Whoami200Response**](Whoami200Response.md)

### Authorization

[ApiBearerJwt](../README.md#ApiBearerJwt)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


# PharmaObservatory::PapersApi

All URIs are relative to *https://pharmaobservatory.com*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**papers_get**](PapersApi.md#papers_get) | **GET** /api/v1/papers/{id} | One paper |
| [**papers_list**](PapersApi.md#papers_list) | **GET** /api/v1/papers | List papers |
| [**papers_paper_author_ids**](PapersApi.md#papers_paper_author_ids) | **GET** /api/v1/papers/{id}/paper_author_ids | Paper author ids |
| [**papers_paper_citations**](PapersApi.md#papers_paper_citations) | **GET** /api/v1/papers/{id}/paper_citations | Paper citations |
| [**papers_paper_pkg_orcids**](PapersApi.md#papers_paper_pkg_orcids) | **GET** /api/v1/papers/{id}/paper_pkg_orcids | Paper ORCIDs via PKG |


## papers_get

> <PapersRecord> papers_get(id)

One paper

### Examples

```ruby
require 'time'
require 'pharmaobservatory'
# setup authorization
PharmaObservatory.configure do |config|
  # Configure Bearer authorization (JWT): ApiBearerJwt
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PharmaObservatory::PapersApi.new
id = 11704028 # Integer | 

begin
  # One paper
  result = api_instance.papers_get(id)
  p result
rescue PharmaObservatory::ApiError => e
  puts "Error when calling PapersApi->papers_get: #{e}"
end
```

#### Using the papers_get_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<PapersRecord>, Integer, Hash)> papers_get_with_http_info(id)

```ruby
begin
  # One paper
  data, status_code, headers = api_instance.papers_get_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <PapersRecord>
rescue PharmaObservatory::ApiError => e
  puts "Error when calling PapersApi->papers_get_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **Integer** |  |  |

### Return type

[**PapersRecord**](PapersRecord.md)

### Authorization

[ApiBearerJwt](../README.md#ApiBearerJwt)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## papers_list

> <PapersResponse> papers_list(opts)

List papers

### Examples

```ruby
require 'time'
require 'pharmaobservatory'
# setup authorization
PharmaObservatory.configure do |config|
  # Configure Bearer authorization (JWT): ApiBearerJwt
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PharmaObservatory::PapersApi.new
opts = {
  cursor: 'cursor_example', # String | The next_cursor of the previous page. Opaque; it is bound to the filters and the warehouse build that issued it.
  limit: 56, # Integer | Rows per page, up to 500 (default 50).
  sort: 'sort_example', # String | Comma separated columns, a leading minus for descending: sort=a,-b.
  group_by: 'group_by_example', # String | A dimension to group by; a date takes :year, :quarter or :month.
  measure: 'measure_example' # String | count, sum(col), avg(col), min(col), max(col), median(col) or count_distinct(col).
}

begin
  # List papers
  result = api_instance.papers_list(opts)
  p result
rescue PharmaObservatory::ApiError => e
  puts "Error when calling PapersApi->papers_list: #{e}"
end
```

#### Using the papers_list_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<PapersResponse>, Integer, Hash)> papers_list_with_http_info(opts)

```ruby
begin
  # List papers
  data, status_code, headers = api_instance.papers_list_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <PapersResponse>
rescue PharmaObservatory::ApiError => e
  puts "Error when calling PapersApi->papers_list_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **cursor** | **String** | The next_cursor of the previous page. Opaque; it is bound to the filters and the warehouse build that issued it. | [optional] |
| **limit** | **Integer** | Rows per page, up to 500 (default 50). | [optional] |
| **sort** | **String** | Comma separated columns, a leading minus for descending: sort&#x3D;a,-b. | [optional] |
| **group_by** | **String** | A dimension to group by; a date takes :year, :quarter or :month. | [optional] |
| **measure** | **String** | count, sum(col), avg(col), min(col), max(col), median(col) or count_distinct(col). | [optional] |

### Return type

[**PapersResponse**](PapersResponse.md)

### Authorization

[ApiBearerJwt](../README.md#ApiBearerJwt)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## papers_paper_author_ids

> <PaperAuthorIdsResponse> papers_paper_author_ids(id, opts)

Paper author ids

### Examples

```ruby
require 'time'
require 'pharmaobservatory'
# setup authorization
PharmaObservatory.configure do |config|
  # Configure Bearer authorization (JWT): ApiBearerJwt
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PharmaObservatory::PapersApi.new
id = 11704028 # Integer | 
opts = {
  cursor: 'cursor_example', # String | The next_cursor of the previous page. Opaque; it is bound to the filters and the warehouse build that issued it.
  limit: 56, # Integer | Rows per page, up to 500 (default 50).
  sort: 'sort_example', # String | Comma separated columns, a leading minus for descending: sort=a,-b.
  group_by: 'group_by_example', # String | A dimension to group by; a date takes :year, :quarter or :month.
  measure: 'measure_example' # String | count, sum(col), avg(col), min(col), max(col), median(col) or count_distinct(col).
}

begin
  # Paper author ids
  result = api_instance.papers_paper_author_ids(id, opts)
  p result
rescue PharmaObservatory::ApiError => e
  puts "Error when calling PapersApi->papers_paper_author_ids: #{e}"
end
```

#### Using the papers_paper_author_ids_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<PaperAuthorIdsResponse>, Integer, Hash)> papers_paper_author_ids_with_http_info(id, opts)

```ruby
begin
  # Paper author ids
  data, status_code, headers = api_instance.papers_paper_author_ids_with_http_info(id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <PaperAuthorIdsResponse>
rescue PharmaObservatory::ApiError => e
  puts "Error when calling PapersApi->papers_paper_author_ids_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **Integer** |  |  |
| **cursor** | **String** | The next_cursor of the previous page. Opaque; it is bound to the filters and the warehouse build that issued it. | [optional] |
| **limit** | **Integer** | Rows per page, up to 500 (default 50). | [optional] |
| **sort** | **String** | Comma separated columns, a leading minus for descending: sort&#x3D;a,-b. | [optional] |
| **group_by** | **String** | A dimension to group by; a date takes :year, :quarter or :month. | [optional] |
| **measure** | **String** | count, sum(col), avg(col), min(col), max(col), median(col) or count_distinct(col). | [optional] |

### Return type

[**PaperAuthorIdsResponse**](PaperAuthorIdsResponse.md)

### Authorization

[ApiBearerJwt](../README.md#ApiBearerJwt)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## papers_paper_citations

> <PaperCitationsResponse> papers_paper_citations(id, opts)

Paper citations

### Examples

```ruby
require 'time'
require 'pharmaobservatory'
# setup authorization
PharmaObservatory.configure do |config|
  # Configure Bearer authorization (JWT): ApiBearerJwt
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PharmaObservatory::PapersApi.new
id = 11704028 # Integer | 
opts = {
  cursor: 'cursor_example', # String | The next_cursor of the previous page. Opaque; it is bound to the filters and the warehouse build that issued it.
  limit: 56, # Integer | Rows per page, up to 500 (default 50).
  sort: 'sort_example', # String | Comma separated columns, a leading minus for descending: sort=a,-b.
  group_by: 'group_by_example', # String | A dimension to group by; a date takes :year, :quarter or :month.
  measure: 'measure_example' # String | count, sum(col), avg(col), min(col), max(col), median(col) or count_distinct(col).
}

begin
  # Paper citations
  result = api_instance.papers_paper_citations(id, opts)
  p result
rescue PharmaObservatory::ApiError => e
  puts "Error when calling PapersApi->papers_paper_citations: #{e}"
end
```

#### Using the papers_paper_citations_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<PaperCitationsResponse>, Integer, Hash)> papers_paper_citations_with_http_info(id, opts)

```ruby
begin
  # Paper citations
  data, status_code, headers = api_instance.papers_paper_citations_with_http_info(id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <PaperCitationsResponse>
rescue PharmaObservatory::ApiError => e
  puts "Error when calling PapersApi->papers_paper_citations_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **Integer** |  |  |
| **cursor** | **String** | The next_cursor of the previous page. Opaque; it is bound to the filters and the warehouse build that issued it. | [optional] |
| **limit** | **Integer** | Rows per page, up to 500 (default 50). | [optional] |
| **sort** | **String** | Comma separated columns, a leading minus for descending: sort&#x3D;a,-b. | [optional] |
| **group_by** | **String** | A dimension to group by; a date takes :year, :quarter or :month. | [optional] |
| **measure** | **String** | count, sum(col), avg(col), min(col), max(col), median(col) or count_distinct(col). | [optional] |

### Return type

[**PaperCitationsResponse**](PaperCitationsResponse.md)

### Authorization

[ApiBearerJwt](../README.md#ApiBearerJwt)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## papers_paper_pkg_orcids

> <PaperPkgOrcidsResponse> papers_paper_pkg_orcids(id, opts)

Paper ORCIDs via PKG

### Examples

```ruby
require 'time'
require 'pharmaobservatory'
# setup authorization
PharmaObservatory.configure do |config|
  # Configure Bearer authorization (JWT): ApiBearerJwt
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PharmaObservatory::PapersApi.new
id = 11704028 # Integer | 
opts = {
  cursor: 'cursor_example', # String | The next_cursor of the previous page. Opaque; it is bound to the filters and the warehouse build that issued it.
  limit: 56, # Integer | Rows per page, up to 500 (default 50).
  sort: 'sort_example', # String | Comma separated columns, a leading minus for descending: sort=a,-b.
  group_by: 'group_by_example', # String | A dimension to group by; a date takes :year, :quarter or :month.
  measure: 'measure_example' # String | count, sum(col), avg(col), min(col), max(col), median(col) or count_distinct(col).
}

begin
  # Paper ORCIDs via PKG
  result = api_instance.papers_paper_pkg_orcids(id, opts)
  p result
rescue PharmaObservatory::ApiError => e
  puts "Error when calling PapersApi->papers_paper_pkg_orcids: #{e}"
end
```

#### Using the papers_paper_pkg_orcids_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<PaperPkgOrcidsResponse>, Integer, Hash)> papers_paper_pkg_orcids_with_http_info(id, opts)

```ruby
begin
  # Paper ORCIDs via PKG
  data, status_code, headers = api_instance.papers_paper_pkg_orcids_with_http_info(id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <PaperPkgOrcidsResponse>
rescue PharmaObservatory::ApiError => e
  puts "Error when calling PapersApi->papers_paper_pkg_orcids_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **Integer** |  |  |
| **cursor** | **String** | The next_cursor of the previous page. Opaque; it is bound to the filters and the warehouse build that issued it. | [optional] |
| **limit** | **Integer** | Rows per page, up to 500 (default 50). | [optional] |
| **sort** | **String** | Comma separated columns, a leading minus for descending: sort&#x3D;a,-b. | [optional] |
| **group_by** | **String** | A dimension to group by; a date takes :year, :quarter or :month. | [optional] |
| **measure** | **String** | count, sum(col), avg(col), min(col), max(col), median(col) or count_distinct(col). | [optional] |

### Return type

[**PaperPkgOrcidsResponse**](PaperPkgOrcidsResponse.md)

### Authorization

[ApiBearerJwt](../README.md#ApiBearerJwt)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


# PharmaObservatory::PaperPkgOrcidsRow

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pmid** | **String** | The held paper&#39;s PubMed id: the entry key for the papers object type. | [optional] |
| **author_seq** | **Integer** | The 1-based author position on the byline. | [optional] |
| **byline_name** | **String** | The author&#39;s name as the byline gives it. | [optional] |
| **pkg_orcid** | **String** | The ORCID iD PubMed Knowledge Graph names at this position: ORCID via PKG, a lower tier than nlm_orcid. | [optional] |
| **nlm_orcid** | **String** | The ORCID the NLM XML carries on this byline, null when it carries none. Never merged with pkg_orcid. | [optional] |
| **nlm_relation** | **String** | nlm_absent when the byline has no NLM ORCID, nlm_same when it equals pkg_orcid, nlm_differs when it differs. | [optional] |
| **release_id** | **String** | The PubMed Knowledge Graph release the row came from. | [optional] |

## Example

```ruby
require 'pharmaobservatory'

instance = PharmaObservatory::PaperPkgOrcidsRow.new(
  pmid: null,
  author_seq: null,
  byline_name: null,
  pkg_orcid: null,
  nlm_orcid: null,
  nlm_relation: null,
  release_id: null
)
```


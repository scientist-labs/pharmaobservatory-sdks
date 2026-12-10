# PharmaObservatory::PaperAuthorIdsRow

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pmid** | **String** | The held paper&#39;s PubMed id: the entry key for the papers object type. | [optional] |
| **author_seq** | **Integer** | The byline position of the author on the paper, 1 for the first author. | [optional] |
| **author_name** | **String** | The author&#39;s name as PubMed prints it on this byline. PKG supplies no name; this is not a name for the author id. | [optional] |
| **aid** | **Integer** | The PKG author id on this byline, never 0. A probabilistic identity, not an ORCID. | [optional] |
| **h_index** | **Integer** | PKG&#39;s h-index for the author id over all of PubMed, by the PKG release. | [optional] |
| **paper_num** | **Integer** | PKG&#39;s count of papers under the author id over all of PubMed. Differs from the number of papers the literature core holds under it. | [optional] |
| **begin_year** | **Integer** | The first publication year PKG records for the author id. | [optional] |
| **recent_year** | **Integer** | The most recent publication year PKG records for the author id. | [optional] |
| **release_id** | **String** | The PubMed Knowledge Graph release the id came from. | [optional] |

## Example

```ruby
require 'pharmaobservatory'

instance = PharmaObservatory::PaperAuthorIdsRow.new(
  pmid: null,
  author_seq: null,
  author_name: null,
  aid: null,
  h_index: null,
  paper_num: null,
  begin_year: null,
  recent_year: null,
  release_id: null
)
```


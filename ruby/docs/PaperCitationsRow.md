# PharmaObservatory::PaperCitationsRow

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pmid** | **String** | The held paper&#39;s PubMed id: the entry key for the papers object type. | [optional] |
| **direction** | **String** | cites when other_pmid is a paper pmid cites; cited_by when other_pmid cites pmid. | [optional] |
| **other_pmid** | **String** | The PubMed id of the paper at the other end of the citation. | [optional] |
| **other_held** | **Boolean** | True when the literature core holds the other paper, so its title, journal, year and study design are filled. | [optional] |
| **other_title** | **String** | The other paper&#39;s title when held; null otherwise. | [optional] |
| **other_journal** | **String** | The other paper&#39;s journal title when held; null otherwise. | [optional] |
| **other_pub_year** | **Integer** | The other paper&#39;s publication year when held; null otherwise. | [optional] |
| **other_evidence_type** | **String** | The other paper&#39;s study-design label when held; null otherwise. | [optional] |
| **release_id** | **String** | The PubMed Knowledge Graph release the edge came from. | [optional] |

## Example

```ruby
require 'pharmaobservatory'

instance = PharmaObservatory::PaperCitationsRow.new(
  pmid: null,
  direction: null,
  other_pmid: null,
  other_held: null,
  other_title: null,
  other_journal: null,
  other_pub_year: null,
  other_evidence_type: null,
  release_id: null
)
```


# PharmaObservatory::PapersRow

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pmid** | **String** | The PubMed id: the entry key for the papers object type. | [optional] |
| **title** | **String** | The paper&#39;s title. | [optional] |
| **journal_title** | **String** | The journal&#39;s title. | [optional] |
| **pub_year** | **Integer** | The publication year. | [optional] |
| **evidence_type** | **String** | The paper&#39;s study-design label, one normalized publication type by study-design priority. | [optional] |
| **n_cites** | **Integer** | How many papers this paper cites, as PubMed Knowledge Graph holds the edges; null when it holds no edge for the paper. | [optional] |
| **n_cites_held** | **Integer** | Of n_cites, how many cited papers the literature core holds; null when PubMed Knowledge Graph holds no edge for the paper. | [optional] |
| **n_cited_by** | **Integer** | How many papers cite this paper, as PubMed Knowledge Graph holds the edges; null when it holds no edge for the paper. | [optional] |
| **n_cited_by_held** | **Integer** | Of n_cited_by, how many citing papers the literature core holds; null when PubMed Knowledge Graph holds no edge for the paper. | [optional] |

## Example

```ruby
require 'pharmaobservatory'

instance = PharmaObservatory::PapersRow.new(
  pmid: null,
  title: null,
  journal_title: null,
  pub_year: null,
  evidence_type: null,
  n_cites: null,
  n_cites_held: null,
  n_cited_by: null,
  n_cited_by_held: null
)
```


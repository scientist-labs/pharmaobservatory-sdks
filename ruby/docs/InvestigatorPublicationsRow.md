# PharmaObservatory::InvestigatorPublicationsRow

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **investigator_person_id** | **String** | The investigator&#39;s resolved person key, the id in the web page address (/people/&lt;id&gt;). The entry key of the investigators object type. | [optional] |
| **pmid** | **String** | The PubMed id of the publication. | [optional] |
| **paper_url** | **String** | Site-relative path of this paper&#39;s page on the app (/app/papers/&lt;pmid&gt;): the citations, scores and entities of the paper. A signed-in page, not the public-domain PubMed record. | [optional] |
| **pubmed_url** | **String** | The PubMed record of the paper (https://pubmed.ncbi.nlm.nih.gov/&lt;pmid&gt;/), the secondary link beside paper_url. | [optional] |
| **link_basis** | **String** | authored when the person is linked to the paper as an author; trial_reference when a trial the person is on registers the paper (not authorship). | [optional] |
| **author_position** | **String** | first, middle or last for an authored row; null for a trial_reference row. | [optional] |
| **author_match_method** | **String** | How the author was matched to the person (orcid, name_on_linked_trial and so on); null for a trial_reference row. | [optional] |
| **citation** | **String** | The citation as a registered trial cites the paper (null when no trial cites it). | [optional] |
| **title** | **String** | The paper&#39;s title (null when no registered trial cites it). | [optional] |
| **pub_year** | **Integer** | The publication year (null when no registered trial cites the paper). | [optional] |
| **n_trials_citing** | **Integer** | Registered trials that cite the paper (null when none does). | [optional] |
| **pkg_author_id** | **Integer** | The PKG author id on the person&#39;s byline for an authored row, when the paper&#39;s PKG byline count matches ours and PKG resolved the byline; null otherwise and for a trial_reference row. A probabilistic PKG identity, not an ORCID. | [optional] |

## Example

```ruby
require 'pharmaobservatory'

instance = PharmaObservatory::InvestigatorPublicationsRow.new(
  investigator_person_id: null,
  pmid: null,
  paper_url: null,
  pubmed_url: null,
  link_basis: null,
  author_position: null,
  author_match_method: null,
  citation: null,
  title: null,
  pub_year: null,
  n_trials_citing: null,
  pkg_author_id: null
)
```


# PharmaObservatory::PersonAuthorIdsRow

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **investigator_person_id** | **String** | The investigator&#39;s resolved person key, the id in the web page address (/people/&lt;id&gt;). The entry key of the investigators object type. | [optional] |
| **aid** | **Integer** | The PKG author id, never 0. | [optional] |
| **n_linked_bylines** | **Integer** | How many of the person&#39;s already-linked bylines carry this author id. | [optional] |
| **link_bases** | **String** | How the person was linked to those bylines, comma-joined: ledger, orcid, trial_corroborated. | [optional] |
| **h_index** | **Integer** | PKG&#39;s h-index for the author id over all of PubMed. | [optional] |
| **paper_num** | **Integer** | PKG&#39;s count of papers under the author id over all of PubMed. | [optional] |
| **begin_year** | **Integer** | The first publication year PKG records for the author id. | [optional] |
| **recent_year** | **Integer** | The most recent publication year PKG records for the author id. | [optional] |
| **n_held_papers_same_aid** | **Integer** | Held papers PKG puts under this author id. | [optional] |
| **n_held_papers_not_linked** | **Integer** | Of n_held_papers_same_aid, the papers that are not among this person&#39;s linked papers. | [optional] |
| **release_id** | **String** | The PubMed Knowledge Graph release the id came from. | [optional] |

## Example

```ruby
require 'pharmaobservatory'

instance = PharmaObservatory::PersonAuthorIdsRow.new(
  investigator_person_id: null,
  aid: null,
  n_linked_bylines: null,
  link_bases: null,
  h_index: null,
  paper_num: null,
  begin_year: null,
  recent_year: null,
  n_held_papers_same_aid: null,
  n_held_papers_not_linked: null,
  release_id: null
)
```


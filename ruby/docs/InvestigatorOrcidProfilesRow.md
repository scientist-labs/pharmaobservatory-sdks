# PharmaObservatory::InvestigatorOrcidProfilesRow

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **investigator_person_id** | **String** | The investigator&#39;s resolved person key, the id in the web page address (/people/&lt;id&gt;). The entry key of the investigators object type. | [optional] |
| **orcid** | **String** | The bare ORCID iD (0000-0000-0000-000X). | [optional] |
| **orcid_url** | **String** | The public ORCID record, https://orcid.org/&lt;iD&gt;. | [optional] |
| **keywords** | **Array&lt;String&gt;** | The keywords the researcher made public on ORCID, sorted; empty when there are none. | [optional] |
| **researcher_urls** | **Array&lt;String&gt;** | The researcher URLs made public on ORCID, http and https only, sorted; empty when there are none. | [optional] |
| **n_keywords** | **Integer** | The number of keywords. | [optional] |
| **n_researcher_urls** | **Integer** | The number of researcher URLs. | [optional] |

## Example

```ruby
require 'pharmaobservatory'

instance = PharmaObservatory::InvestigatorOrcidProfilesRow.new(
  investigator_person_id: null,
  orcid: null,
  orcid_url: null,
  keywords: null,
  researcher_urls: null,
  n_keywords: null,
  n_researcher_urls: null
)
```


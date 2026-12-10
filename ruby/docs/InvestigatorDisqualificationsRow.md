# PharmaObservatory::InvestigatorDisqualificationsRow

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **investigator_person_id** | **String** | The investigator&#39;s resolved person key, the id in the web page address (/people/&lt;id&gt;). The entry key of the investigators object type. | [optional] |
| **disqualification_id** | **String** | The listed proceeding&#39;s id (a hash of the listed name and the FDA center). | [optional] |
| **listed_name** | **String** | The investigator&#39;s name as the FDA list files it (&#39;last, first, degree&#39;). | [optional] |
| **city** | **String** | The city FDA lists for the investigator (null when the list gives none). | [optional] |
| **state** | **String** | The state FDA lists for the investigator, as filed. | [optional] |
| **center** | **String** | The FDA center that ran the proceeding, as filed (CDER, CBER, CDRH or CVM). | [optional] |
| **status_label** | **String** | The proceeding&#39;s status exactly as the FDA lists it, without the footnote marker. | [optional] |
| **status_group** | **String** | A grouping of status_label for filtering: disqualified (Disqualified, Totally Restricted), restricted, restrictions_removed, reinstated, not_disqualified, adequate_assurances or other. | [optional] |
| **status_date** | **Date** | The date of the status (null when the list gives none). | [optional] |
| **nidpoe_date** | **Date** | The date the notice of initiation of disqualification proceedings and opportunity to explain (NIDPOE) was issued. | [optional] |
| **nidpoe_url** | **String** | A link to the NIDPOE letter on the FDA website. | [optional] |
| **nooh_date** | **Date** | The date the notice of opportunity for hearing (NOOH) was issued. | [optional] |
| **nooh_url** | **String** | A link to the NOOH letter on the FDA website. | [optional] |
| **commissioner_decision_date** | **Date** | The date of the Commissioner&#39;s decision. | [optional] |
| **commissioner_decision_url** | **String** | A link to the Commissioner&#39;s decision on the FDA website. | [optional] |
| **match_tier** | **String** | How the listed investigator was matched to the person: curated (a reviewer recorded the decision), high (one person has this name and the listed city agrees), medium (several people share the name and exactly one agrees with the listed city, or the match used a middle-initial-tolerant name), low (a bare-name match that reaches exactly one person, nothing corroborates it). An ambiguous or unresolved name has no person and no row here. | [optional] |
| **match_basis** | **String** | Why the tier holds: decision for curated; the strongest city evidence that agreed (site_city, npi_city; at medium prefixed strict_ or loose_ for the name rung), or for low name_only or name_only_state (the state agrees, the city does not). | [optional] |
| **source_url** | **String** | A link to the FDA proceedings page. | [optional] |

## Example

```ruby
require 'pharmaobservatory'

instance = PharmaObservatory::InvestigatorDisqualificationsRow.new(
  investigator_person_id: null,
  disqualification_id: null,
  listed_name: null,
  city: null,
  state: null,
  center: null,
  status_label: null,
  status_group: null,
  status_date: null,
  nidpoe_date: null,
  nidpoe_url: null,
  nooh_date: null,
  nooh_url: null,
  commissioner_decision_date: null,
  commissioner_decision_url: null,
  match_tier: null,
  match_basis: null,
  source_url: null
)
```


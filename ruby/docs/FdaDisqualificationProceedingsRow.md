# PharmaObservatory::FdaDisqualificationProceedingsRow

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **disqualification_id** | **String** | The listed proceeding&#39;s id (a hash of the listed name and the FDA center). | [optional] |
| **listed_name** | **String** | The investigator&#39;s name as the FDA list files it (&#39;last, first, degree&#39;). | [optional] |
| **city** | **String** | The city FDA lists for the investigator (null when the list gives none). | [optional] |
| **state** | **String** | The state FDA lists for the investigator, as filed (a few rows carry a Canadian province or a malformed value). | [optional] |
| **center** | **String** | The FDA center that ran the proceeding, as filed. | [optional] |
| **status** | **String** | The status exactly as filed, including a trailing footnote marker where the list carries one. | [optional] |
| **status_label** | **String** | The status without the footnote marker. | [optional] |
| **status_group** | **String** | A grouping of status_label for filtering: disqualified (Disqualified, Totally Restricted), restricted, restrictions_removed, reinstated, not_disqualified, adequate_assurances or other. | [optional] |
| **status_date** | **Date** | The date of the status (null when the list gives none). | [optional] |
| **nidpoe_date** | **Date** | The date the notice of initiation of disqualification proceedings and opportunity to explain (NIDPOE) was issued. | [optional] |
| **nidpoe_url** | **String** | A link to the NIDPOE letter on the FDA website. | [optional] |
| **nooh_date** | **Date** | The date the notice of opportunity for hearing (NOOH) was issued. | [optional] |
| **nooh_url** | **String** | A link to the NOOH letter on the FDA website. | [optional] |
| **po_report_date** | **Date** | The date of the Presiding Officer&#39;s report. | [optional] |
| **po_report_url** | **String** | A link to the Presiding Officer&#39;s report on the FDA website. | [optional] |
| **commissioner_decision_date** | **Date** | The date of the Commissioner&#39;s decision. | [optional] |
| **commissioner_decision_url** | **String** | A link to the Commissioner&#39;s decision on the FDA website. | [optional] |
| **investigator_person_id** | **String** | The matched investigator&#39;s resolved person key, the id in the web page address (/people/&lt;id&gt;); null when the name did not reach a person. The entry key of the investigators object type. | [optional] |
| **match_tier** | **String** | How the listed investigator was matched to a person: curated, high, medium, low (a bare-name match, nothing corroborates it), ambiguous (several candidates, none chosen) or unresolved (no person record found, or a loose name candidate nothing corroborates). | [optional] |
| **match_basis** | **String** | Why the tier holds, for example site_city or npi_city for high, name_only for low, multi_uncorroborated or name_only_geo_conflict for ambiguous, no_candidate for unresolved. | [optional] |
| **source_url** | **String** | A link to the FDA proceedings page. | [optional] |

## Example

```ruby
require 'pharmaobservatory'

instance = PharmaObservatory::FdaDisqualificationProceedingsRow.new(
  disqualification_id: null,
  listed_name: null,
  city: null,
  state: null,
  center: null,
  status: null,
  status_label: null,
  status_group: null,
  status_date: null,
  nidpoe_date: null,
  nidpoe_url: null,
  nooh_date: null,
  nooh_url: null,
  po_report_date: null,
  po_report_url: null,
  commissioner_decision_date: null,
  commissioner_decision_url: null,
  investigator_person_id: null,
  match_tier: null,
  match_basis: null,
  source_url: null
)
```


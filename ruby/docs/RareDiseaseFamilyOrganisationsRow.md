# PharmaObservatory::RareDiseaseFamilyOrganisationsRow

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **family_organisation_id** | **String** | The identifier of the (family, organisation) pair. | [optional] |
| **family_id** | **String** | The MONDO identifier of the family, the key of rare_disease_families. | [optional] |
| **family_name** | **String** | The family&#39;s name as MONDO files it. | [optional] |
| **parent_orpha_code** | **String** | The ORPHA code of the family&#39;s own term when it is an active Orphanet concept; null otherwise. The entry key from rare_diseases. | [optional] |
| **patient_organisation_id** | **String** | The organisation&#39;s id, as on the patient_organisation dataset: a spine organisation id when the organisation folded onto one we already hold, else pag:&lt;registrable domain of its website&gt;. | [optional] |
| **serves_family** | **Boolean** | True when the organisation declares the family&#39;s own disease (an Orphanet concept whose MONDO term is the family, or the family&#39;s own condition when it is listed); false when it declares only diseases below the family. | [optional] |
| **family_edge_verdict** | **String** | The verdict over the organisation&#39;s declarations of the family&#39;s own disease: serves, unclear (asked and not callable) or unjudged (not yet asked); null when serves_family is false. | [optional] |
| **edge_verdict** | **String** | The verdict over all the organisation&#39;s declarations in the family: serves when any serves, else unclear when any is unclear, else unjudged. The rows that serve are organisation_serves_count on rare_disease_families. | [optional] |
| **served_orpha_codes** | **Array&lt;String&gt;** | The ORPHA codes of the diseases of the family the organisation declares (the family&#39;s own concepts and the diseases below it), by disease name then code; empty when its only declaration is the family&#39;s own condition. Parallel to served_disease_names and served_edge_verdicts. | [optional] |
| **served_disease_names** | **Array&lt;String&gt;** | The preferred names of those diseases, in the same order as served_orpha_codes. | [optional] |
| **served_edge_verdicts** | **Array&lt;String&gt;** | The verdict of the organisation&#39;s declaration of each of those diseases, in the same order as served_orpha_codes. | [optional] |
| **served_disease_count** | **Integer** | How many diseases of the family the organisation declares; the length of served_orpha_codes. | [optional] |
| **member_disease_count** | **Integer** | Of served_disease_count, the diseases strictly below the family. | [optional] |
| **declared_scope** | **String** | How much of its work the organisation says the disease is on its representative statement: sole_focus, one_of_several or umbrella; null when it states none. | [optional] |
| **declared_name** | **String** | The disease name the organisation declared on its representative statement. | [optional] |
| **source_url** | **String** | The page of the organisation&#39;s own website the representative statement came from. | [optional] |
| **retrieved_on** | **Date** | The date that page was retrieved. | [optional] |
| **credit** | **String** | The source credit line for the row: Source: &lt;organisation name&gt;, &lt;page address&gt;, retrieved &lt;date&gt;. Mandatory wherever the row is shown. | [optional] |
| **source_release** | **String** | The MONDO release the family was read from. | [optional] |
| **license_name** | **String** | The licence of the MONDO release. | [optional] |
| **attribution** | **String** | The attribution line the sources require; quote it with any figure taken from the row. | [optional] |

## Example

```ruby
require 'pharmaobservatory'

instance = PharmaObservatory::RareDiseaseFamilyOrganisationsRow.new(
  family_organisation_id: null,
  family_id: null,
  family_name: null,
  parent_orpha_code: null,
  patient_organisation_id: null,
  serves_family: null,
  family_edge_verdict: null,
  edge_verdict: null,
  served_orpha_codes: null,
  served_disease_names: null,
  served_edge_verdicts: null,
  served_disease_count: null,
  member_disease_count: null,
  declared_scope: null,
  declared_name: null,
  source_url: null,
  retrieved_on: null,
  credit: null,
  source_release: null,
  license_name: null,
  attribution: null
)
```


# PharmaObservatory::RareDiseaseFamiliesRow

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **family_id** | **String** | The family&#39;s MONDO identifier (MONDO:0005298). The key of rare_disease_family_members. | [optional] |
| **family_name** | **String** | The MONDO term&#39;s name as filed, with its own capitalisation and any oddities. | [optional] |
| **slug** | **String** | A stable lower-case name for the family, the same rule as the rare disease slug; the MONDO digits are appended when two families would share one. | [optional] |
| **mondo_depth** | **Integer** | The family term&#39;s shortest distance to a MONDO root, in subClassOf steps. | [optional] |
| **member_count** | **Integer** | How many active rare diseases sit strictly below the family, on either membership basis. | [optional] |
| **disease_count** | **Integer** | member_count plus the family&#39;s own Orphanet concept or concepts, counted once each. | [optional] |
| **disease_with_organisation_count** | **Integer** | Of disease_count, how many rare diseases at least one organisation declares. | [optional] |
| **child_family_count** | **Integer** | How many MONDO terms in the graph are a direct child of the family&#39;s term, families or not. | [optional] |
| **parent_kind** | **String** | What the family&#39;s own term is: rare_disease (an active Orphanet concept), condition (a MeSH condition with no such concept) or mondo_term (neither). | [optional] |
| **parent_orpha_code** | **String** | The ORPHA code of the family&#39;s own term when it is an active Orphanet concept; null otherwise. | [optional] |
| **parent_condition_ui** | **String** | The MeSH condition id the family&#39;s own term cross-references, where one resolves; null otherwise. | [optional] |
| **parent_is_listed** | **Boolean** | True when the family&#39;s own term has a page on findsupportfor.com: an active Orphanet concept, or a condition the organisation search has covered. False for a bare MONDO term and for a condition not yet searched. | [optional] |
| **organisation_count** | **Integer** | Distinct patient organisations that declare a disease in the family (or the family&#39;s own condition when it is listed), each counted once however many of the diseases it declares. | [optional] |
| **organisation_serves_count** | **Integer** | Of organisation_count, those with at least one declared edge in the family judged as serving people with the disease; the rest are unclear or not yet judged and are still counted in organisation_count. | [optional] |
| **family_organisation_count** | **Integer** | Of organisation_count, the organisations that declare the family&#39;s own disease (an Orphanet concept whose MONDO term is the family, or the family&#39;s own condition when it is listed), as against only a disease below it. The rows are on rare_disease_family_organisations. | [optional] |
| **source_release** | **String** | The MONDO release the family was read from. | [optional] |
| **source_url** | **String** | The URL of the MONDO source the row was read from. | [optional] |
| **license_name** | **String** | The licence of the MONDO release. | [optional] |
| **attribution** | **String** | The attribution line the sources require (the Orphanet alignment and the MONDO release); quote it with any figure taken from the row. | [optional] |

## Example

```ruby
require 'pharmaobservatory'

instance = PharmaObservatory::RareDiseaseFamiliesRow.new(
  family_id: null,
  family_name: null,
  slug: null,
  mondo_depth: null,
  member_count: null,
  disease_count: null,
  disease_with_organisation_count: null,
  child_family_count: null,
  parent_kind: null,
  parent_orpha_code: null,
  parent_condition_ui: null,
  parent_is_listed: null,
  organisation_count: null,
  organisation_serves_count: null,
  family_organisation_count: null,
  source_release: null,
  source_url: null,
  license_name: null,
  attribution: null
)
```


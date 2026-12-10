# PharmaObservatory::OrphanDesignationsRow

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **orphan_designation_id** | **String** | The designation key: fda: or ema: followed by the source&#39;s own identifier. One row per designation as filed by one authority. | [optional] |
| **designating_authority** | **String** | The regulator that filed the designation: FDA or EMA. | [optional] |
| **jurisdiction** | **String** | The jurisdiction of the authority: United States or European Union. | [optional] |
| **source_designation_id** | **String** | The authority&#39;s own designation id: the EU designation number for EMA, a hash of the filed fields for FDA (the FDA export carries no stable row id). | [optional] |
| **molecule_id** | **String** | The molecule key of the drug the filed product resolved to; null when the product did not resolve to a drug on the spine (the row keeps its filed text). The entry key for the drugs object type. | [optional] |
| **molecule_name** | **String** | The resolved drug&#39;s display name; null when the product did not resolve. | [optional] |
| **drug_match_tier** | **String** | How the product resolved to a drug: xref_name (the trial intervention crosswalk), unii_registry (the FDA substance registry), ambiguous (reached more than one drug, never a pick) or unresolved. | [optional] |
| **product_name_as_filed** | **String** | The product as the regulator filed it: the generic or substance name. | [optional] |
| **trade_name_as_filed** | **String** | The trade name as filed, where the regulator files one (FDA, and EMA for a medicine that was later authorised). | [optional] |
| **designated_condition_as_filed** | **String** | The condition the designation covers, in the regulator&#39;s own words, never rewritten. | [optional] |
| **designation_intent** | **String** | treatment, prevention or diagnosis, read from a leading Treatment of, Prevention of or Diagnosis of in the filed text; null otherwise. | [optional] |
| **disease_key** | **String** | The rare disease the condition resolved to (orpha: plus the ORPHA code); null when it did not resolve to a rare disease. | [optional] |
| **disease_name** | **String** | The preferred name of the resolved rare disease; null when unresolved. | [optional] |
| **condition_id** | **String** | The MeSH descriptor id the condition resolved to when it reached a condition and no rare disease; null otherwise. | [optional] |
| **condition_name** | **String** | The MeSH descriptor name of condition_id. | [optional] |
| **disease_target_kind** | **String** | What the condition resolved to: rare_disease, condition (a MeSH condition, no rare-disease page) or none. | [optional] |
| **disease_match_tier** | **String** | The label the condition matched: orpha_preferred_name, orpha_synonym, condition_name, condition_synonym, ambiguous or unresolved. | [optional] |
| **disease_match_variant** | **String** | The text rewrite that produced the match: exact, intent_prefix_removed, parenthetical_removed, singular, spelling, or none. | [optional] |
| **status_as_filed** | **String** | The designation status as the regulator filed it. | [optional] |
| **status_class** | **String** | A closed map of the filed status: designated, designated_approved, withdrawn, expired, refused (an EMA negative opinion: the designation was not granted) or other. | [optional] |
| **designation_date** | **Date** | The designation date, or for an EMA refusal the date of the refusal; null where the regulator files none. | [optional] |
| **approved_for_designated_use** | **Boolean** | True or false where the source files whether the product holds a marketing approval for the designated use (FDA); null for EMA, whose report does not file it. A designation is not itself an approval. | [optional] |
| **marketing_approval_date** | **Date** | The earliest FDA marketing approval date filed against the designation; null otherwise. | [optional] |
| **approved_indication_as_filed** | **String** | The labeled indication of the earliest FDA marketing approval filed against the designation, as filed; null otherwise. | [optional] |
| **exclusivity_end_date** | **Date** | The latest FDA orphan exclusivity end date filed against the designation; null otherwise. | [optional] |
| **sponsor_name_as_filed** | **String** | The sponsor as FDA filed it; null for EMA. Not resolved to an organisation. | [optional] |
| **source_url** | **String** | The regulator&#39;s page for the designation (EMA) or the FDA orphan designation search page (FDA). | [optional] |
| **attribution** | **String** | The source credit line the row carries wherever it is shown. | [optional] |

## Example

```ruby
require 'pharmaobservatory'

instance = PharmaObservatory::OrphanDesignationsRow.new(
  orphan_designation_id: null,
  designating_authority: null,
  jurisdiction: null,
  source_designation_id: null,
  molecule_id: null,
  molecule_name: null,
  drug_match_tier: null,
  product_name_as_filed: null,
  trade_name_as_filed: null,
  designated_condition_as_filed: null,
  designation_intent: null,
  disease_key: null,
  disease_name: null,
  condition_id: null,
  condition_name: null,
  disease_target_kind: null,
  disease_match_tier: null,
  disease_match_variant: null,
  status_as_filed: null,
  status_class: null,
  designation_date: null,
  approved_for_designated_use: null,
  marketing_approval_date: null,
  approved_indication_as_filed: null,
  exclusivity_end_date: null,
  sponsor_name_as_filed: null,
  source_url: null,
  attribution: null
)
```


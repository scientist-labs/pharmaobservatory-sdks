# PharmaObservatory::RareDiseasesRow

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **orpha_code** | **String** | The ORPHA code of the disease, the digits in the web page address (/rare-diseases/558). The entry key of the rare_diseases object type. | [optional] |
| **disease_key** | **String** | The disease key (orpha: plus the ORPHA code). An attribute, not an id: the entry key is orpha_code. | [optional] |
| **preferred_name** | **String** | The disease&#39;s preferred English name. | [optional] |
| **aliases** | **Array&lt;String&gt;** | English synonyms Orphanet lists for the disease. | [optional] |
| **definition** | **String** | The Orphanet definition of the disease as plain text (markup and character references removed, a literal greater-than or less-than sign kept); null when Orphanet files none. | [optional] |
| **onset_labels** | **Array&lt;String&gt;** | The ages of onset Orphanet states for the disease, in its own words and in life-stage order (Antenatal, Neonatal, Infancy, Childhood, Adolescent, Adult, Elderly, All ages); empty when none is stated. | [optional] |
| **inheritance_labels** | **Array&lt;String&gt;** | The inheritance modes Orphanet states for the disease, in its own words and in alphabetical order; empty when none is stated. Not applicable, Unknown and Not yet documented are not modes and are left out. | [optional] |
| **concept_type** | **String** | Whether the concept is a group of disorders, a disorder or a subtype. | [optional] |
| **status** | **String** | The concept&#39;s lifecycle state in Orphanet (active or deprecated). | [optional] |
| **ordo_entity_type** | **String** | The entity type the Orphanet Rare Disease Ontology gives the concept. | [optional] |
| **orphanet_disorder_type** | **String** | The disorder type in Orphanet&#39;s classification of rare diseases. | [optional] |
| **orphanet_disorder_group** | **String** | The disorder group in Orphanet&#39;s classification of rare diseases. | [optional] |
| **gene_evidence_state** | **String** | known_causal when at least one gene assertion is a disease-causing mutation assessed by Orphanet, weaker_only when only other gene assertions exist, none when there is no gene assertion. | [optional] |
| **n_genes** | **Integer** | Distinct genes asserted for the disease. | [optional] |
| **n_known_causal_genes** | **Integer** | Distinct genes whose assertion is a disease-causing mutation assessed by Orphanet. | [optional] |
| **prevalence_band** | **String** | The Orphanet point-prevalence band chosen for the disease, one of six literals; null when no documented band exists. | [optional] |
| **prevalence_band_geography** | **String** | The geography of the observation the prevalence band comes from (Worldwide, Europe, a country or region as Orphanet files it); null when prevalence_band is null. | [optional] |
| **rarity_status_gb** | **String** | The disease&#39;s rarity status under the UK definition, from the latest assessment (rare, not_rare, unknown or conflicting); null when not assessed. | [optional] |
| **rarity_status_eu** | **String** | The disease&#39;s rarity status under the European Union definition, from the latest assessment (rare, not_rare, unknown or conflicting); null when not assessed. | [optional] |
| **trial_coverage_state** | **String** | no_bridge when the disease maps to no MeSH condition, bridged_no_trials when it maps to a condition with no trial, trials when at least one trial is linked. | [optional] |
| **n_trials_exact_direct** | **Integer** | Trials linked through an exact mapping whose own condition list names the disease. Count within this column only. | [optional] |
| **n_trials_exact_broader** | **Integer** | Trials linked through an exact mapping to a broader condition than the trial studies. Count within this column only. | [optional] |
| **n_trials_unspecified** | **Integer** | Trials linked through a MONDO cross-reference that states no relation. Count within this column only. | [optional] |
| **n_trials_open_direct** | **Integer** | Of the trials counted in n_trials_exact_direct, those open to enrolment (recruiting, not yet recruiting, enrolling by invitation). Count within this column only; 0 when the disease has no trial vocabulary mapping. | [optional] |
| **patient_organisations_searched_at** | **Time** | When the patient organisation discovery search last ran without error for this disease, in UTC. Null when it was never searched; a deprecated concept is never searched. | [optional] |
| **n_patient_organisations** | **Integer** | Patient organisations whose pages declare this disease. 0 when none is listed; read patient_organisations_searched_at to tell searched from never searched. | [optional] |
| **n_patient_organisations_confirmed** | **Integer** | Of n_patient_organisations, those whose declared edge is judged to serve the disease. The rest are unclear or not yet judged. | [optional] |
| **n_patient_organisations_related** | **Integer** | Organisations that do not declare this disease but declare a broader or narrower one. Never added to n_patient_organisations. | [optional] |
| **site_coverage_state** | **String** | Whether study sites were computed for the exact mapping: computed, no_mapping (no exact trial mapping; the broader and unspecified arms are counted separately), no_trials, or no_site_data. | [optional] |
| **n_sites_exact** | **Integer** | Study sites of the trials under the exact mapping, emitted by the site coverage mart. Null unless site_coverage_state is computed: null means sites were not computed, never 0. | [optional] |
| **n_exact_mesh_conditions** | **Integer** | MeSH conditions the disease maps to with an exact relation. | [optional] |
| **merges_into_condition_id** | **String** | The single MeSH condition the web merges this disease into, set only when exactly one exact MeSH match exists. | [optional] |
| **icd10_coding_state** | **String** | How Orphanet aligns the disease to ICD-10: exact, directional, unstated or unaligned. | [optional] |
| **icd11_coding_state** | **String** | How Orphanet aligns the disease to ICD-11: exact, directional, unstated or unaligned. | [optional] |
| **source_release** | **String** | The Orphadata Science release the row was read from. | [optional] |
| **license_name** | **String** | The licence of the Orphadata Science release. | [optional] |
| **attribution** | **String** | The attribution line the source requires; quote it with any figure taken from the row. | [optional] |

## Example

```ruby
require 'pharmaobservatory'

instance = PharmaObservatory::RareDiseasesRow.new(
  orpha_code: null,
  disease_key: null,
  preferred_name: null,
  aliases: null,
  definition: null,
  onset_labels: null,
  inheritance_labels: null,
  concept_type: null,
  status: null,
  ordo_entity_type: null,
  orphanet_disorder_type: null,
  orphanet_disorder_group: null,
  gene_evidence_state: null,
  n_genes: null,
  n_known_causal_genes: null,
  prevalence_band: null,
  prevalence_band_geography: null,
  rarity_status_gb: null,
  rarity_status_eu: null,
  trial_coverage_state: null,
  n_trials_exact_direct: null,
  n_trials_exact_broader: null,
  n_trials_unspecified: null,
  n_trials_open_direct: null,
  patient_organisations_searched_at: null,
  n_patient_organisations: null,
  n_patient_organisations_confirmed: null,
  n_patient_organisations_related: null,
  site_coverage_state: null,
  n_sites_exact: null,
  n_exact_mesh_conditions: null,
  merges_into_condition_id: null,
  icd10_coding_state: null,
  icd11_coding_state: null,
  source_release: null,
  license_name: null,
  attribution: null
)
```


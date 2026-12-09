# RareDiseasesRow

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**orpha_code** | Option<**String**> | The ORPHA code of the disease, the digits in the web page address (/rare-diseases/558). The entry key of the rare_diseases object type. | [optional]
**disease_key** | Option<**String**> | The disease key (orpha: plus the ORPHA code). An attribute, not an id: the entry key is orpha_code. | [optional]
**preferred_name** | Option<**String**> | The disease's preferred English name. | [optional]
**aliases** | Option<**Vec<String>**> | English synonyms Orphanet lists for the disease. | [optional]
**definition** | Option<**String**> | The Orphanet definition of the disease as plain text (markup and character references removed, a literal greater-than or less-than sign kept); null when Orphanet files none. | [optional]
**onset_labels** | Option<**Vec<String>**> | The ages of onset Orphanet states for the disease, in its own words and in life-stage order (Antenatal, Neonatal, Infancy, Childhood, Adolescent, Adult, Elderly, All ages); empty when none is stated. | [optional]
**inheritance_labels** | Option<**Vec<String>**> | The inheritance modes Orphanet states for the disease, in its own words and in alphabetical order; empty when none is stated. Not applicable, Unknown and Not yet documented are not modes and are left out. | [optional]
**concept_type** | Option<**String**> | Whether the concept is a group of disorders, a disorder or a subtype. | [optional]
**status** | Option<**String**> | The concept's lifecycle state in Orphanet (active or deprecated). | [optional]
**ordo_entity_type** | Option<**String**> | The entity type the Orphanet Rare Disease Ontology gives the concept. | [optional]
**orphanet_disorder_type** | Option<**String**> | The disorder type in Orphanet's classification of rare diseases. | [optional]
**orphanet_disorder_group** | Option<**String**> | The disorder group in Orphanet's classification of rare diseases. | [optional]
**gene_evidence_state** | Option<**String**> | known_causal when at least one gene assertion is a disease-causing mutation assessed by Orphanet, weaker_only when only other gene assertions exist, none when there is no gene assertion. | [optional]
**n_genes** | Option<**i64**> | Distinct genes asserted for the disease. | [optional]
**n_known_causal_genes** | Option<**i64**> | Distinct genes whose assertion is a disease-causing mutation assessed by Orphanet. | [optional]
**prevalence_band** | Option<**String**> | The Orphanet point-prevalence band chosen for the disease, one of six literals; null when no documented band exists. | [optional]
**prevalence_band_geography** | Option<**String**> | The geography of the observation the prevalence band comes from (Worldwide, Europe, a country or region as Orphanet files it); null when prevalence_band is null. | [optional]
**rarity_status_gb** | Option<**String**> | The disease's rarity status under the UK definition, from the latest assessment (rare, not_rare, unknown or conflicting); null when not assessed. | [optional]
**rarity_status_eu** | Option<**String**> | The disease's rarity status under the European Union definition, from the latest assessment (rare, not_rare, unknown or conflicting); null when not assessed. | [optional]
**trial_coverage_state** | Option<**String**> | no_bridge when the disease maps to no MeSH condition, bridged_no_trials when it maps to a condition with no trial, trials when at least one trial is linked. | [optional]
**n_trials_exact_direct** | Option<**i64**> | Trials linked through an exact mapping whose own condition list names the disease. Count within this column only. | [optional]
**n_trials_exact_broader** | Option<**i64**> | Trials linked through an exact mapping to a broader condition than the trial studies. Count within this column only. | [optional]
**n_trials_unspecified** | Option<**i64**> | Trials linked through a MONDO cross-reference that states no relation. Count within this column only. | [optional]
**n_trials_open_direct** | Option<**i64**> | Of the trials counted in n_trials_exact_direct, those open to enrolment (recruiting, not yet recruiting, enrolling by invitation). Count within this column only; 0 when the disease has no trial vocabulary mapping. | [optional]
**patient_organisations_searched_at** | Option<**String**> | When the patient organisation discovery search last ran without error for this disease, in UTC. Null when it was never searched; a deprecated concept is never searched. | [optional]
**n_patient_organisations** | Option<**i64**> | Patient organisations whose pages declare this disease. 0 when none is listed; read patient_organisations_searched_at to tell searched from never searched. | [optional]
**n_patient_organisations_confirmed** | Option<**i64**> | Of n_patient_organisations, those whose declared edge is judged to serve the disease. The rest are unclear or not yet judged. | [optional]
**n_patient_organisations_related** | Option<**i64**> | Organisations that do not declare this disease but declare a broader or narrower one. Never added to n_patient_organisations. | [optional]
**site_coverage_state** | Option<**String**> | Whether study sites were computed for the exact mapping: computed, no_mapping (no exact trial mapping; the broader and unspecified arms are counted separately), no_trials, or no_site_data. | [optional]
**n_sites_exact** | Option<**i64**> | Study sites of the trials under the exact mapping, emitted by the site coverage mart. Null unless site_coverage_state is computed: null means sites were not computed, never 0. | [optional]
**n_exact_mesh_conditions** | Option<**i64**> | MeSH conditions the disease maps to with an exact relation. | [optional]
**merges_into_condition_id** | Option<**String**> | The single MeSH condition the web merges this disease into, set only when exactly one exact MeSH match exists. | [optional]
**icd10_coding_state** | Option<**String**> | How Orphanet aligns the disease to ICD-10: exact, directional, unstated or unaligned. | [optional]
**icd11_coding_state** | Option<**String**> | How Orphanet aligns the disease to ICD-11: exact, directional, unstated or unaligned. | [optional]
**source_release** | Option<**String**> | The Orphadata Science release the row was read from. | [optional]
**license_name** | Option<**String**> | The licence of the Orphadata Science release. | [optional]
**attribution** | Option<**String**> | The attribution line the source requires; quote it with any figure taken from the row. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



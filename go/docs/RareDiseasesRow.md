# RareDiseasesRow

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**OrphaCode** | Pointer to **NullableString** | The ORPHA code of the disease, the digits in the web page address (/rare-diseases/558). The entry key of the rare_diseases object type. | [optional] 
**DiseaseKey** | Pointer to **NullableString** | The disease key (orpha: plus the ORPHA code). An attribute, not an id: the entry key is orpha_code. | [optional] 
**PreferredName** | Pointer to **NullableString** | The disease&#39;s preferred English name. | [optional] 
**Aliases** | Pointer to **[]string** | English synonyms Orphanet lists for the disease. | [optional] 
**Definition** | Pointer to **NullableString** | The Orphanet definition of the disease as plain text (markup and character references removed, a literal greater-than or less-than sign kept); null when Orphanet files none. | [optional] 
**OnsetLabels** | Pointer to **[]string** | The ages of onset Orphanet states for the disease, in its own words and in life-stage order (Antenatal, Neonatal, Infancy, Childhood, Adolescent, Adult, Elderly, All ages); empty when none is stated. | [optional] 
**InheritanceLabels** | Pointer to **[]string** | The inheritance modes Orphanet states for the disease, in its own words and in alphabetical order; empty when none is stated. Not applicable, Unknown and Not yet documented are not modes and are left out. | [optional] 
**ConceptType** | Pointer to **NullableString** | Whether the concept is a group of disorders, a disorder or a subtype. | [optional] 
**Status** | Pointer to **NullableString** | The concept&#39;s lifecycle state in Orphanet (active or deprecated). | [optional] 
**OrdoEntityType** | Pointer to **NullableString** | The entity type the Orphanet Rare Disease Ontology gives the concept. | [optional] 
**OrphanetDisorderType** | Pointer to **NullableString** | The disorder type in Orphanet&#39;s classification of rare diseases. | [optional] 
**OrphanetDisorderGroup** | Pointer to **NullableString** | The disorder group in Orphanet&#39;s classification of rare diseases. | [optional] 
**GeneEvidenceState** | Pointer to **NullableString** | known_causal when at least one gene assertion is a disease-causing mutation assessed by Orphanet, weaker_only when only other gene assertions exist, none when there is no gene assertion. | [optional] 
**NGenes** | Pointer to **NullableInt64** | Distinct genes asserted for the disease. | [optional] 
**NKnownCausalGenes** | Pointer to **NullableInt64** | Distinct genes whose assertion is a disease-causing mutation assessed by Orphanet. | [optional] 
**PrevalenceBand** | Pointer to **NullableString** | The Orphanet point-prevalence band chosen for the disease, one of six literals; null when no documented band exists. | [optional] 
**PrevalenceBandGeography** | Pointer to **NullableString** | The geography of the observation the prevalence band comes from (Worldwide, Europe, a country or region as Orphanet files it); null when prevalence_band is null. | [optional] 
**RarityStatusGb** | Pointer to **NullableString** | The disease&#39;s rarity status under the UK definition, from the latest assessment (rare, not_rare, unknown or conflicting); null when not assessed. | [optional] 
**RarityStatusEu** | Pointer to **NullableString** | The disease&#39;s rarity status under the European Union definition, from the latest assessment (rare, not_rare, unknown or conflicting); null when not assessed. | [optional] 
**TrialCoverageState** | Pointer to **NullableString** | no_bridge when the disease maps to no MeSH condition, bridged_no_trials when it maps to a condition with no trial, trials when at least one trial is linked. | [optional] 
**NTrialsExactDirect** | Pointer to **NullableInt64** | Trials linked through an exact mapping whose own condition list names the disease. Count within this column only. | [optional] 
**NTrialsExactBroader** | Pointer to **NullableInt64** | Trials linked through an exact mapping to a broader condition than the trial studies. Count within this column only. | [optional] 
**NTrialsUnspecified** | Pointer to **NullableInt64** | Trials linked through a MONDO cross-reference that states no relation. Count within this column only. | [optional] 
**NTrialsOpenDirect** | Pointer to **NullableInt64** | Of the trials counted in n_trials_exact_direct, those open to enrolment (recruiting, not yet recruiting, enrolling by invitation). Count within this column only; 0 when the disease has no trial vocabulary mapping. | [optional] 
**PatientOrganisationsSearchedAt** | Pointer to **NullableTime** | When the patient organisation discovery search last ran without error for this disease, in UTC. Null when it was never searched; a deprecated concept is never searched. | [optional] 
**NPatientOrganisations** | Pointer to **NullableInt64** | Patient organisations whose pages declare this disease. 0 when none is listed; read patient_organisations_searched_at to tell searched from never searched. | [optional] 
**NPatientOrganisationsConfirmed** | Pointer to **NullableInt64** | Of n_patient_organisations, those whose declared edge is judged to serve the disease. The rest are unclear or not yet judged. | [optional] 
**NPatientOrganisationsRelated** | Pointer to **NullableInt64** | Organisations that do not declare this disease but declare a broader or narrower one. Never added to n_patient_organisations. | [optional] 
**SiteCoverageState** | Pointer to **NullableString** | Whether study sites were computed for the exact mapping: computed, no_mapping (no exact trial mapping; the broader and unspecified arms are counted separately), no_trials, or no_site_data. | [optional] 
**NSitesExact** | Pointer to **NullableInt64** | Study sites of the trials under the exact mapping, emitted by the site coverage mart. Null unless site_coverage_state is computed: null means sites were not computed, never 0. | [optional] 
**NExactMeshConditions** | Pointer to **NullableInt64** | MeSH conditions the disease maps to with an exact relation. | [optional] 
**MergesIntoConditionId** | Pointer to **NullableString** | The single MeSH condition the web merges this disease into, set only when exactly one exact MeSH match exists. | [optional] 
**Icd10CodingState** | Pointer to **NullableString** | How Orphanet aligns the disease to ICD-10: exact, directional, unstated or unaligned. | [optional] 
**Icd11CodingState** | Pointer to **NullableString** | How Orphanet aligns the disease to ICD-11: exact, directional, unstated or unaligned. | [optional] 
**SourceRelease** | Pointer to **NullableString** | The Orphadata Science release the row was read from. | [optional] 
**LicenseName** | Pointer to **NullableString** | The licence of the Orphadata Science release. | [optional] 
**Attribution** | Pointer to **NullableString** | The attribution line the source requires; quote it with any figure taken from the row. | [optional] 

## Methods

### NewRareDiseasesRow

`func NewRareDiseasesRow() *RareDiseasesRow`

NewRareDiseasesRow instantiates a new RareDiseasesRow object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewRareDiseasesRowWithDefaults

`func NewRareDiseasesRowWithDefaults() *RareDiseasesRow`

NewRareDiseasesRowWithDefaults instantiates a new RareDiseasesRow object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetOrphaCode

`func (o *RareDiseasesRow) GetOrphaCode() string`

GetOrphaCode returns the OrphaCode field if non-nil, zero value otherwise.

### GetOrphaCodeOk

`func (o *RareDiseasesRow) GetOrphaCodeOk() (*string, bool)`

GetOrphaCodeOk returns a tuple with the OrphaCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrphaCode

`func (o *RareDiseasesRow) SetOrphaCode(v string)`

SetOrphaCode sets OrphaCode field to given value.

### HasOrphaCode

`func (o *RareDiseasesRow) HasOrphaCode() bool`

HasOrphaCode returns a boolean if a field has been set.

### SetOrphaCodeNil

`func (o *RareDiseasesRow) SetOrphaCodeNil(b bool)`

 SetOrphaCodeNil sets the value for OrphaCode to be an explicit nil

### UnsetOrphaCode
`func (o *RareDiseasesRow) UnsetOrphaCode()`

UnsetOrphaCode ensures that no value is present for OrphaCode, not even an explicit nil
### GetDiseaseKey

`func (o *RareDiseasesRow) GetDiseaseKey() string`

GetDiseaseKey returns the DiseaseKey field if non-nil, zero value otherwise.

### GetDiseaseKeyOk

`func (o *RareDiseasesRow) GetDiseaseKeyOk() (*string, bool)`

GetDiseaseKeyOk returns a tuple with the DiseaseKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDiseaseKey

`func (o *RareDiseasesRow) SetDiseaseKey(v string)`

SetDiseaseKey sets DiseaseKey field to given value.

### HasDiseaseKey

`func (o *RareDiseasesRow) HasDiseaseKey() bool`

HasDiseaseKey returns a boolean if a field has been set.

### SetDiseaseKeyNil

`func (o *RareDiseasesRow) SetDiseaseKeyNil(b bool)`

 SetDiseaseKeyNil sets the value for DiseaseKey to be an explicit nil

### UnsetDiseaseKey
`func (o *RareDiseasesRow) UnsetDiseaseKey()`

UnsetDiseaseKey ensures that no value is present for DiseaseKey, not even an explicit nil
### GetPreferredName

`func (o *RareDiseasesRow) GetPreferredName() string`

GetPreferredName returns the PreferredName field if non-nil, zero value otherwise.

### GetPreferredNameOk

`func (o *RareDiseasesRow) GetPreferredNameOk() (*string, bool)`

GetPreferredNameOk returns a tuple with the PreferredName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreferredName

`func (o *RareDiseasesRow) SetPreferredName(v string)`

SetPreferredName sets PreferredName field to given value.

### HasPreferredName

`func (o *RareDiseasesRow) HasPreferredName() bool`

HasPreferredName returns a boolean if a field has been set.

### SetPreferredNameNil

`func (o *RareDiseasesRow) SetPreferredNameNil(b bool)`

 SetPreferredNameNil sets the value for PreferredName to be an explicit nil

### UnsetPreferredName
`func (o *RareDiseasesRow) UnsetPreferredName()`

UnsetPreferredName ensures that no value is present for PreferredName, not even an explicit nil
### GetAliases

`func (o *RareDiseasesRow) GetAliases() []string`

GetAliases returns the Aliases field if non-nil, zero value otherwise.

### GetAliasesOk

`func (o *RareDiseasesRow) GetAliasesOk() (*[]string, bool)`

GetAliasesOk returns a tuple with the Aliases field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAliases

`func (o *RareDiseasesRow) SetAliases(v []string)`

SetAliases sets Aliases field to given value.

### HasAliases

`func (o *RareDiseasesRow) HasAliases() bool`

HasAliases returns a boolean if a field has been set.

### SetAliasesNil

`func (o *RareDiseasesRow) SetAliasesNil(b bool)`

 SetAliasesNil sets the value for Aliases to be an explicit nil

### UnsetAliases
`func (o *RareDiseasesRow) UnsetAliases()`

UnsetAliases ensures that no value is present for Aliases, not even an explicit nil
### GetDefinition

`func (o *RareDiseasesRow) GetDefinition() string`

GetDefinition returns the Definition field if non-nil, zero value otherwise.

### GetDefinitionOk

`func (o *RareDiseasesRow) GetDefinitionOk() (*string, bool)`

GetDefinitionOk returns a tuple with the Definition field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefinition

`func (o *RareDiseasesRow) SetDefinition(v string)`

SetDefinition sets Definition field to given value.

### HasDefinition

`func (o *RareDiseasesRow) HasDefinition() bool`

HasDefinition returns a boolean if a field has been set.

### SetDefinitionNil

`func (o *RareDiseasesRow) SetDefinitionNil(b bool)`

 SetDefinitionNil sets the value for Definition to be an explicit nil

### UnsetDefinition
`func (o *RareDiseasesRow) UnsetDefinition()`

UnsetDefinition ensures that no value is present for Definition, not even an explicit nil
### GetOnsetLabels

`func (o *RareDiseasesRow) GetOnsetLabels() []string`

GetOnsetLabels returns the OnsetLabels field if non-nil, zero value otherwise.

### GetOnsetLabelsOk

`func (o *RareDiseasesRow) GetOnsetLabelsOk() (*[]string, bool)`

GetOnsetLabelsOk returns a tuple with the OnsetLabels field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOnsetLabels

`func (o *RareDiseasesRow) SetOnsetLabels(v []string)`

SetOnsetLabels sets OnsetLabels field to given value.

### HasOnsetLabels

`func (o *RareDiseasesRow) HasOnsetLabels() bool`

HasOnsetLabels returns a boolean if a field has been set.

### SetOnsetLabelsNil

`func (o *RareDiseasesRow) SetOnsetLabelsNil(b bool)`

 SetOnsetLabelsNil sets the value for OnsetLabels to be an explicit nil

### UnsetOnsetLabels
`func (o *RareDiseasesRow) UnsetOnsetLabels()`

UnsetOnsetLabels ensures that no value is present for OnsetLabels, not even an explicit nil
### GetInheritanceLabels

`func (o *RareDiseasesRow) GetInheritanceLabels() []string`

GetInheritanceLabels returns the InheritanceLabels field if non-nil, zero value otherwise.

### GetInheritanceLabelsOk

`func (o *RareDiseasesRow) GetInheritanceLabelsOk() (*[]string, bool)`

GetInheritanceLabelsOk returns a tuple with the InheritanceLabels field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInheritanceLabels

`func (o *RareDiseasesRow) SetInheritanceLabels(v []string)`

SetInheritanceLabels sets InheritanceLabels field to given value.

### HasInheritanceLabels

`func (o *RareDiseasesRow) HasInheritanceLabels() bool`

HasInheritanceLabels returns a boolean if a field has been set.

### SetInheritanceLabelsNil

`func (o *RareDiseasesRow) SetInheritanceLabelsNil(b bool)`

 SetInheritanceLabelsNil sets the value for InheritanceLabels to be an explicit nil

### UnsetInheritanceLabels
`func (o *RareDiseasesRow) UnsetInheritanceLabels()`

UnsetInheritanceLabels ensures that no value is present for InheritanceLabels, not even an explicit nil
### GetConceptType

`func (o *RareDiseasesRow) GetConceptType() string`

GetConceptType returns the ConceptType field if non-nil, zero value otherwise.

### GetConceptTypeOk

`func (o *RareDiseasesRow) GetConceptTypeOk() (*string, bool)`

GetConceptTypeOk returns a tuple with the ConceptType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConceptType

`func (o *RareDiseasesRow) SetConceptType(v string)`

SetConceptType sets ConceptType field to given value.

### HasConceptType

`func (o *RareDiseasesRow) HasConceptType() bool`

HasConceptType returns a boolean if a field has been set.

### SetConceptTypeNil

`func (o *RareDiseasesRow) SetConceptTypeNil(b bool)`

 SetConceptTypeNil sets the value for ConceptType to be an explicit nil

### UnsetConceptType
`func (o *RareDiseasesRow) UnsetConceptType()`

UnsetConceptType ensures that no value is present for ConceptType, not even an explicit nil
### GetStatus

`func (o *RareDiseasesRow) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *RareDiseasesRow) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *RareDiseasesRow) SetStatus(v string)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *RareDiseasesRow) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### SetStatusNil

`func (o *RareDiseasesRow) SetStatusNil(b bool)`

 SetStatusNil sets the value for Status to be an explicit nil

### UnsetStatus
`func (o *RareDiseasesRow) UnsetStatus()`

UnsetStatus ensures that no value is present for Status, not even an explicit nil
### GetOrdoEntityType

`func (o *RareDiseasesRow) GetOrdoEntityType() string`

GetOrdoEntityType returns the OrdoEntityType field if non-nil, zero value otherwise.

### GetOrdoEntityTypeOk

`func (o *RareDiseasesRow) GetOrdoEntityTypeOk() (*string, bool)`

GetOrdoEntityTypeOk returns a tuple with the OrdoEntityType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrdoEntityType

`func (o *RareDiseasesRow) SetOrdoEntityType(v string)`

SetOrdoEntityType sets OrdoEntityType field to given value.

### HasOrdoEntityType

`func (o *RareDiseasesRow) HasOrdoEntityType() bool`

HasOrdoEntityType returns a boolean if a field has been set.

### SetOrdoEntityTypeNil

`func (o *RareDiseasesRow) SetOrdoEntityTypeNil(b bool)`

 SetOrdoEntityTypeNil sets the value for OrdoEntityType to be an explicit nil

### UnsetOrdoEntityType
`func (o *RareDiseasesRow) UnsetOrdoEntityType()`

UnsetOrdoEntityType ensures that no value is present for OrdoEntityType, not even an explicit nil
### GetOrphanetDisorderType

`func (o *RareDiseasesRow) GetOrphanetDisorderType() string`

GetOrphanetDisorderType returns the OrphanetDisorderType field if non-nil, zero value otherwise.

### GetOrphanetDisorderTypeOk

`func (o *RareDiseasesRow) GetOrphanetDisorderTypeOk() (*string, bool)`

GetOrphanetDisorderTypeOk returns a tuple with the OrphanetDisorderType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrphanetDisorderType

`func (o *RareDiseasesRow) SetOrphanetDisorderType(v string)`

SetOrphanetDisorderType sets OrphanetDisorderType field to given value.

### HasOrphanetDisorderType

`func (o *RareDiseasesRow) HasOrphanetDisorderType() bool`

HasOrphanetDisorderType returns a boolean if a field has been set.

### SetOrphanetDisorderTypeNil

`func (o *RareDiseasesRow) SetOrphanetDisorderTypeNil(b bool)`

 SetOrphanetDisorderTypeNil sets the value for OrphanetDisorderType to be an explicit nil

### UnsetOrphanetDisorderType
`func (o *RareDiseasesRow) UnsetOrphanetDisorderType()`

UnsetOrphanetDisorderType ensures that no value is present for OrphanetDisorderType, not even an explicit nil
### GetOrphanetDisorderGroup

`func (o *RareDiseasesRow) GetOrphanetDisorderGroup() string`

GetOrphanetDisorderGroup returns the OrphanetDisorderGroup field if non-nil, zero value otherwise.

### GetOrphanetDisorderGroupOk

`func (o *RareDiseasesRow) GetOrphanetDisorderGroupOk() (*string, bool)`

GetOrphanetDisorderGroupOk returns a tuple with the OrphanetDisorderGroup field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrphanetDisorderGroup

`func (o *RareDiseasesRow) SetOrphanetDisorderGroup(v string)`

SetOrphanetDisorderGroup sets OrphanetDisorderGroup field to given value.

### HasOrphanetDisorderGroup

`func (o *RareDiseasesRow) HasOrphanetDisorderGroup() bool`

HasOrphanetDisorderGroup returns a boolean if a field has been set.

### SetOrphanetDisorderGroupNil

`func (o *RareDiseasesRow) SetOrphanetDisorderGroupNil(b bool)`

 SetOrphanetDisorderGroupNil sets the value for OrphanetDisorderGroup to be an explicit nil

### UnsetOrphanetDisorderGroup
`func (o *RareDiseasesRow) UnsetOrphanetDisorderGroup()`

UnsetOrphanetDisorderGroup ensures that no value is present for OrphanetDisorderGroup, not even an explicit nil
### GetGeneEvidenceState

`func (o *RareDiseasesRow) GetGeneEvidenceState() string`

GetGeneEvidenceState returns the GeneEvidenceState field if non-nil, zero value otherwise.

### GetGeneEvidenceStateOk

`func (o *RareDiseasesRow) GetGeneEvidenceStateOk() (*string, bool)`

GetGeneEvidenceStateOk returns a tuple with the GeneEvidenceState field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGeneEvidenceState

`func (o *RareDiseasesRow) SetGeneEvidenceState(v string)`

SetGeneEvidenceState sets GeneEvidenceState field to given value.

### HasGeneEvidenceState

`func (o *RareDiseasesRow) HasGeneEvidenceState() bool`

HasGeneEvidenceState returns a boolean if a field has been set.

### SetGeneEvidenceStateNil

`func (o *RareDiseasesRow) SetGeneEvidenceStateNil(b bool)`

 SetGeneEvidenceStateNil sets the value for GeneEvidenceState to be an explicit nil

### UnsetGeneEvidenceState
`func (o *RareDiseasesRow) UnsetGeneEvidenceState()`

UnsetGeneEvidenceState ensures that no value is present for GeneEvidenceState, not even an explicit nil
### GetNGenes

`func (o *RareDiseasesRow) GetNGenes() int64`

GetNGenes returns the NGenes field if non-nil, zero value otherwise.

### GetNGenesOk

`func (o *RareDiseasesRow) GetNGenesOk() (*int64, bool)`

GetNGenesOk returns a tuple with the NGenes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNGenes

`func (o *RareDiseasesRow) SetNGenes(v int64)`

SetNGenes sets NGenes field to given value.

### HasNGenes

`func (o *RareDiseasesRow) HasNGenes() bool`

HasNGenes returns a boolean if a field has been set.

### SetNGenesNil

`func (o *RareDiseasesRow) SetNGenesNil(b bool)`

 SetNGenesNil sets the value for NGenes to be an explicit nil

### UnsetNGenes
`func (o *RareDiseasesRow) UnsetNGenes()`

UnsetNGenes ensures that no value is present for NGenes, not even an explicit nil
### GetNKnownCausalGenes

`func (o *RareDiseasesRow) GetNKnownCausalGenes() int64`

GetNKnownCausalGenes returns the NKnownCausalGenes field if non-nil, zero value otherwise.

### GetNKnownCausalGenesOk

`func (o *RareDiseasesRow) GetNKnownCausalGenesOk() (*int64, bool)`

GetNKnownCausalGenesOk returns a tuple with the NKnownCausalGenes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNKnownCausalGenes

`func (o *RareDiseasesRow) SetNKnownCausalGenes(v int64)`

SetNKnownCausalGenes sets NKnownCausalGenes field to given value.

### HasNKnownCausalGenes

`func (o *RareDiseasesRow) HasNKnownCausalGenes() bool`

HasNKnownCausalGenes returns a boolean if a field has been set.

### SetNKnownCausalGenesNil

`func (o *RareDiseasesRow) SetNKnownCausalGenesNil(b bool)`

 SetNKnownCausalGenesNil sets the value for NKnownCausalGenes to be an explicit nil

### UnsetNKnownCausalGenes
`func (o *RareDiseasesRow) UnsetNKnownCausalGenes()`

UnsetNKnownCausalGenes ensures that no value is present for NKnownCausalGenes, not even an explicit nil
### GetPrevalenceBand

`func (o *RareDiseasesRow) GetPrevalenceBand() string`

GetPrevalenceBand returns the PrevalenceBand field if non-nil, zero value otherwise.

### GetPrevalenceBandOk

`func (o *RareDiseasesRow) GetPrevalenceBandOk() (*string, bool)`

GetPrevalenceBandOk returns a tuple with the PrevalenceBand field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrevalenceBand

`func (o *RareDiseasesRow) SetPrevalenceBand(v string)`

SetPrevalenceBand sets PrevalenceBand field to given value.

### HasPrevalenceBand

`func (o *RareDiseasesRow) HasPrevalenceBand() bool`

HasPrevalenceBand returns a boolean if a field has been set.

### SetPrevalenceBandNil

`func (o *RareDiseasesRow) SetPrevalenceBandNil(b bool)`

 SetPrevalenceBandNil sets the value for PrevalenceBand to be an explicit nil

### UnsetPrevalenceBand
`func (o *RareDiseasesRow) UnsetPrevalenceBand()`

UnsetPrevalenceBand ensures that no value is present for PrevalenceBand, not even an explicit nil
### GetPrevalenceBandGeography

`func (o *RareDiseasesRow) GetPrevalenceBandGeography() string`

GetPrevalenceBandGeography returns the PrevalenceBandGeography field if non-nil, zero value otherwise.

### GetPrevalenceBandGeographyOk

`func (o *RareDiseasesRow) GetPrevalenceBandGeographyOk() (*string, bool)`

GetPrevalenceBandGeographyOk returns a tuple with the PrevalenceBandGeography field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrevalenceBandGeography

`func (o *RareDiseasesRow) SetPrevalenceBandGeography(v string)`

SetPrevalenceBandGeography sets PrevalenceBandGeography field to given value.

### HasPrevalenceBandGeography

`func (o *RareDiseasesRow) HasPrevalenceBandGeography() bool`

HasPrevalenceBandGeography returns a boolean if a field has been set.

### SetPrevalenceBandGeographyNil

`func (o *RareDiseasesRow) SetPrevalenceBandGeographyNil(b bool)`

 SetPrevalenceBandGeographyNil sets the value for PrevalenceBandGeography to be an explicit nil

### UnsetPrevalenceBandGeography
`func (o *RareDiseasesRow) UnsetPrevalenceBandGeography()`

UnsetPrevalenceBandGeography ensures that no value is present for PrevalenceBandGeography, not even an explicit nil
### GetRarityStatusGb

`func (o *RareDiseasesRow) GetRarityStatusGb() string`

GetRarityStatusGb returns the RarityStatusGb field if non-nil, zero value otherwise.

### GetRarityStatusGbOk

`func (o *RareDiseasesRow) GetRarityStatusGbOk() (*string, bool)`

GetRarityStatusGbOk returns a tuple with the RarityStatusGb field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRarityStatusGb

`func (o *RareDiseasesRow) SetRarityStatusGb(v string)`

SetRarityStatusGb sets RarityStatusGb field to given value.

### HasRarityStatusGb

`func (o *RareDiseasesRow) HasRarityStatusGb() bool`

HasRarityStatusGb returns a boolean if a field has been set.

### SetRarityStatusGbNil

`func (o *RareDiseasesRow) SetRarityStatusGbNil(b bool)`

 SetRarityStatusGbNil sets the value for RarityStatusGb to be an explicit nil

### UnsetRarityStatusGb
`func (o *RareDiseasesRow) UnsetRarityStatusGb()`

UnsetRarityStatusGb ensures that no value is present for RarityStatusGb, not even an explicit nil
### GetRarityStatusEu

`func (o *RareDiseasesRow) GetRarityStatusEu() string`

GetRarityStatusEu returns the RarityStatusEu field if non-nil, zero value otherwise.

### GetRarityStatusEuOk

`func (o *RareDiseasesRow) GetRarityStatusEuOk() (*string, bool)`

GetRarityStatusEuOk returns a tuple with the RarityStatusEu field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRarityStatusEu

`func (o *RareDiseasesRow) SetRarityStatusEu(v string)`

SetRarityStatusEu sets RarityStatusEu field to given value.

### HasRarityStatusEu

`func (o *RareDiseasesRow) HasRarityStatusEu() bool`

HasRarityStatusEu returns a boolean if a field has been set.

### SetRarityStatusEuNil

`func (o *RareDiseasesRow) SetRarityStatusEuNil(b bool)`

 SetRarityStatusEuNil sets the value for RarityStatusEu to be an explicit nil

### UnsetRarityStatusEu
`func (o *RareDiseasesRow) UnsetRarityStatusEu()`

UnsetRarityStatusEu ensures that no value is present for RarityStatusEu, not even an explicit nil
### GetTrialCoverageState

`func (o *RareDiseasesRow) GetTrialCoverageState() string`

GetTrialCoverageState returns the TrialCoverageState field if non-nil, zero value otherwise.

### GetTrialCoverageStateOk

`func (o *RareDiseasesRow) GetTrialCoverageStateOk() (*string, bool)`

GetTrialCoverageStateOk returns a tuple with the TrialCoverageState field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTrialCoverageState

`func (o *RareDiseasesRow) SetTrialCoverageState(v string)`

SetTrialCoverageState sets TrialCoverageState field to given value.

### HasTrialCoverageState

`func (o *RareDiseasesRow) HasTrialCoverageState() bool`

HasTrialCoverageState returns a boolean if a field has been set.

### SetTrialCoverageStateNil

`func (o *RareDiseasesRow) SetTrialCoverageStateNil(b bool)`

 SetTrialCoverageStateNil sets the value for TrialCoverageState to be an explicit nil

### UnsetTrialCoverageState
`func (o *RareDiseasesRow) UnsetTrialCoverageState()`

UnsetTrialCoverageState ensures that no value is present for TrialCoverageState, not even an explicit nil
### GetNTrialsExactDirect

`func (o *RareDiseasesRow) GetNTrialsExactDirect() int64`

GetNTrialsExactDirect returns the NTrialsExactDirect field if non-nil, zero value otherwise.

### GetNTrialsExactDirectOk

`func (o *RareDiseasesRow) GetNTrialsExactDirectOk() (*int64, bool)`

GetNTrialsExactDirectOk returns a tuple with the NTrialsExactDirect field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNTrialsExactDirect

`func (o *RareDiseasesRow) SetNTrialsExactDirect(v int64)`

SetNTrialsExactDirect sets NTrialsExactDirect field to given value.

### HasNTrialsExactDirect

`func (o *RareDiseasesRow) HasNTrialsExactDirect() bool`

HasNTrialsExactDirect returns a boolean if a field has been set.

### SetNTrialsExactDirectNil

`func (o *RareDiseasesRow) SetNTrialsExactDirectNil(b bool)`

 SetNTrialsExactDirectNil sets the value for NTrialsExactDirect to be an explicit nil

### UnsetNTrialsExactDirect
`func (o *RareDiseasesRow) UnsetNTrialsExactDirect()`

UnsetNTrialsExactDirect ensures that no value is present for NTrialsExactDirect, not even an explicit nil
### GetNTrialsExactBroader

`func (o *RareDiseasesRow) GetNTrialsExactBroader() int64`

GetNTrialsExactBroader returns the NTrialsExactBroader field if non-nil, zero value otherwise.

### GetNTrialsExactBroaderOk

`func (o *RareDiseasesRow) GetNTrialsExactBroaderOk() (*int64, bool)`

GetNTrialsExactBroaderOk returns a tuple with the NTrialsExactBroader field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNTrialsExactBroader

`func (o *RareDiseasesRow) SetNTrialsExactBroader(v int64)`

SetNTrialsExactBroader sets NTrialsExactBroader field to given value.

### HasNTrialsExactBroader

`func (o *RareDiseasesRow) HasNTrialsExactBroader() bool`

HasNTrialsExactBroader returns a boolean if a field has been set.

### SetNTrialsExactBroaderNil

`func (o *RareDiseasesRow) SetNTrialsExactBroaderNil(b bool)`

 SetNTrialsExactBroaderNil sets the value for NTrialsExactBroader to be an explicit nil

### UnsetNTrialsExactBroader
`func (o *RareDiseasesRow) UnsetNTrialsExactBroader()`

UnsetNTrialsExactBroader ensures that no value is present for NTrialsExactBroader, not even an explicit nil
### GetNTrialsUnspecified

`func (o *RareDiseasesRow) GetNTrialsUnspecified() int64`

GetNTrialsUnspecified returns the NTrialsUnspecified field if non-nil, zero value otherwise.

### GetNTrialsUnspecifiedOk

`func (o *RareDiseasesRow) GetNTrialsUnspecifiedOk() (*int64, bool)`

GetNTrialsUnspecifiedOk returns a tuple with the NTrialsUnspecified field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNTrialsUnspecified

`func (o *RareDiseasesRow) SetNTrialsUnspecified(v int64)`

SetNTrialsUnspecified sets NTrialsUnspecified field to given value.

### HasNTrialsUnspecified

`func (o *RareDiseasesRow) HasNTrialsUnspecified() bool`

HasNTrialsUnspecified returns a boolean if a field has been set.

### SetNTrialsUnspecifiedNil

`func (o *RareDiseasesRow) SetNTrialsUnspecifiedNil(b bool)`

 SetNTrialsUnspecifiedNil sets the value for NTrialsUnspecified to be an explicit nil

### UnsetNTrialsUnspecified
`func (o *RareDiseasesRow) UnsetNTrialsUnspecified()`

UnsetNTrialsUnspecified ensures that no value is present for NTrialsUnspecified, not even an explicit nil
### GetNTrialsOpenDirect

`func (o *RareDiseasesRow) GetNTrialsOpenDirect() int64`

GetNTrialsOpenDirect returns the NTrialsOpenDirect field if non-nil, zero value otherwise.

### GetNTrialsOpenDirectOk

`func (o *RareDiseasesRow) GetNTrialsOpenDirectOk() (*int64, bool)`

GetNTrialsOpenDirectOk returns a tuple with the NTrialsOpenDirect field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNTrialsOpenDirect

`func (o *RareDiseasesRow) SetNTrialsOpenDirect(v int64)`

SetNTrialsOpenDirect sets NTrialsOpenDirect field to given value.

### HasNTrialsOpenDirect

`func (o *RareDiseasesRow) HasNTrialsOpenDirect() bool`

HasNTrialsOpenDirect returns a boolean if a field has been set.

### SetNTrialsOpenDirectNil

`func (o *RareDiseasesRow) SetNTrialsOpenDirectNil(b bool)`

 SetNTrialsOpenDirectNil sets the value for NTrialsOpenDirect to be an explicit nil

### UnsetNTrialsOpenDirect
`func (o *RareDiseasesRow) UnsetNTrialsOpenDirect()`

UnsetNTrialsOpenDirect ensures that no value is present for NTrialsOpenDirect, not even an explicit nil
### GetPatientOrganisationsSearchedAt

`func (o *RareDiseasesRow) GetPatientOrganisationsSearchedAt() time.Time`

GetPatientOrganisationsSearchedAt returns the PatientOrganisationsSearchedAt field if non-nil, zero value otherwise.

### GetPatientOrganisationsSearchedAtOk

`func (o *RareDiseasesRow) GetPatientOrganisationsSearchedAtOk() (*time.Time, bool)`

GetPatientOrganisationsSearchedAtOk returns a tuple with the PatientOrganisationsSearchedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPatientOrganisationsSearchedAt

`func (o *RareDiseasesRow) SetPatientOrganisationsSearchedAt(v time.Time)`

SetPatientOrganisationsSearchedAt sets PatientOrganisationsSearchedAt field to given value.

### HasPatientOrganisationsSearchedAt

`func (o *RareDiseasesRow) HasPatientOrganisationsSearchedAt() bool`

HasPatientOrganisationsSearchedAt returns a boolean if a field has been set.

### SetPatientOrganisationsSearchedAtNil

`func (o *RareDiseasesRow) SetPatientOrganisationsSearchedAtNil(b bool)`

 SetPatientOrganisationsSearchedAtNil sets the value for PatientOrganisationsSearchedAt to be an explicit nil

### UnsetPatientOrganisationsSearchedAt
`func (o *RareDiseasesRow) UnsetPatientOrganisationsSearchedAt()`

UnsetPatientOrganisationsSearchedAt ensures that no value is present for PatientOrganisationsSearchedAt, not even an explicit nil
### GetNPatientOrganisations

`func (o *RareDiseasesRow) GetNPatientOrganisations() int64`

GetNPatientOrganisations returns the NPatientOrganisations field if non-nil, zero value otherwise.

### GetNPatientOrganisationsOk

`func (o *RareDiseasesRow) GetNPatientOrganisationsOk() (*int64, bool)`

GetNPatientOrganisationsOk returns a tuple with the NPatientOrganisations field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNPatientOrganisations

`func (o *RareDiseasesRow) SetNPatientOrganisations(v int64)`

SetNPatientOrganisations sets NPatientOrganisations field to given value.

### HasNPatientOrganisations

`func (o *RareDiseasesRow) HasNPatientOrganisations() bool`

HasNPatientOrganisations returns a boolean if a field has been set.

### SetNPatientOrganisationsNil

`func (o *RareDiseasesRow) SetNPatientOrganisationsNil(b bool)`

 SetNPatientOrganisationsNil sets the value for NPatientOrganisations to be an explicit nil

### UnsetNPatientOrganisations
`func (o *RareDiseasesRow) UnsetNPatientOrganisations()`

UnsetNPatientOrganisations ensures that no value is present for NPatientOrganisations, not even an explicit nil
### GetNPatientOrganisationsConfirmed

`func (o *RareDiseasesRow) GetNPatientOrganisationsConfirmed() int64`

GetNPatientOrganisationsConfirmed returns the NPatientOrganisationsConfirmed field if non-nil, zero value otherwise.

### GetNPatientOrganisationsConfirmedOk

`func (o *RareDiseasesRow) GetNPatientOrganisationsConfirmedOk() (*int64, bool)`

GetNPatientOrganisationsConfirmedOk returns a tuple with the NPatientOrganisationsConfirmed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNPatientOrganisationsConfirmed

`func (o *RareDiseasesRow) SetNPatientOrganisationsConfirmed(v int64)`

SetNPatientOrganisationsConfirmed sets NPatientOrganisationsConfirmed field to given value.

### HasNPatientOrganisationsConfirmed

`func (o *RareDiseasesRow) HasNPatientOrganisationsConfirmed() bool`

HasNPatientOrganisationsConfirmed returns a boolean if a field has been set.

### SetNPatientOrganisationsConfirmedNil

`func (o *RareDiseasesRow) SetNPatientOrganisationsConfirmedNil(b bool)`

 SetNPatientOrganisationsConfirmedNil sets the value for NPatientOrganisationsConfirmed to be an explicit nil

### UnsetNPatientOrganisationsConfirmed
`func (o *RareDiseasesRow) UnsetNPatientOrganisationsConfirmed()`

UnsetNPatientOrganisationsConfirmed ensures that no value is present for NPatientOrganisationsConfirmed, not even an explicit nil
### GetNPatientOrganisationsRelated

`func (o *RareDiseasesRow) GetNPatientOrganisationsRelated() int64`

GetNPatientOrganisationsRelated returns the NPatientOrganisationsRelated field if non-nil, zero value otherwise.

### GetNPatientOrganisationsRelatedOk

`func (o *RareDiseasesRow) GetNPatientOrganisationsRelatedOk() (*int64, bool)`

GetNPatientOrganisationsRelatedOk returns a tuple with the NPatientOrganisationsRelated field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNPatientOrganisationsRelated

`func (o *RareDiseasesRow) SetNPatientOrganisationsRelated(v int64)`

SetNPatientOrganisationsRelated sets NPatientOrganisationsRelated field to given value.

### HasNPatientOrganisationsRelated

`func (o *RareDiseasesRow) HasNPatientOrganisationsRelated() bool`

HasNPatientOrganisationsRelated returns a boolean if a field has been set.

### SetNPatientOrganisationsRelatedNil

`func (o *RareDiseasesRow) SetNPatientOrganisationsRelatedNil(b bool)`

 SetNPatientOrganisationsRelatedNil sets the value for NPatientOrganisationsRelated to be an explicit nil

### UnsetNPatientOrganisationsRelated
`func (o *RareDiseasesRow) UnsetNPatientOrganisationsRelated()`

UnsetNPatientOrganisationsRelated ensures that no value is present for NPatientOrganisationsRelated, not even an explicit nil
### GetSiteCoverageState

`func (o *RareDiseasesRow) GetSiteCoverageState() string`

GetSiteCoverageState returns the SiteCoverageState field if non-nil, zero value otherwise.

### GetSiteCoverageStateOk

`func (o *RareDiseasesRow) GetSiteCoverageStateOk() (*string, bool)`

GetSiteCoverageStateOk returns a tuple with the SiteCoverageState field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSiteCoverageState

`func (o *RareDiseasesRow) SetSiteCoverageState(v string)`

SetSiteCoverageState sets SiteCoverageState field to given value.

### HasSiteCoverageState

`func (o *RareDiseasesRow) HasSiteCoverageState() bool`

HasSiteCoverageState returns a boolean if a field has been set.

### SetSiteCoverageStateNil

`func (o *RareDiseasesRow) SetSiteCoverageStateNil(b bool)`

 SetSiteCoverageStateNil sets the value for SiteCoverageState to be an explicit nil

### UnsetSiteCoverageState
`func (o *RareDiseasesRow) UnsetSiteCoverageState()`

UnsetSiteCoverageState ensures that no value is present for SiteCoverageState, not even an explicit nil
### GetNSitesExact

`func (o *RareDiseasesRow) GetNSitesExact() int64`

GetNSitesExact returns the NSitesExact field if non-nil, zero value otherwise.

### GetNSitesExactOk

`func (o *RareDiseasesRow) GetNSitesExactOk() (*int64, bool)`

GetNSitesExactOk returns a tuple with the NSitesExact field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNSitesExact

`func (o *RareDiseasesRow) SetNSitesExact(v int64)`

SetNSitesExact sets NSitesExact field to given value.

### HasNSitesExact

`func (o *RareDiseasesRow) HasNSitesExact() bool`

HasNSitesExact returns a boolean if a field has been set.

### SetNSitesExactNil

`func (o *RareDiseasesRow) SetNSitesExactNil(b bool)`

 SetNSitesExactNil sets the value for NSitesExact to be an explicit nil

### UnsetNSitesExact
`func (o *RareDiseasesRow) UnsetNSitesExact()`

UnsetNSitesExact ensures that no value is present for NSitesExact, not even an explicit nil
### GetNExactMeshConditions

`func (o *RareDiseasesRow) GetNExactMeshConditions() int64`

GetNExactMeshConditions returns the NExactMeshConditions field if non-nil, zero value otherwise.

### GetNExactMeshConditionsOk

`func (o *RareDiseasesRow) GetNExactMeshConditionsOk() (*int64, bool)`

GetNExactMeshConditionsOk returns a tuple with the NExactMeshConditions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNExactMeshConditions

`func (o *RareDiseasesRow) SetNExactMeshConditions(v int64)`

SetNExactMeshConditions sets NExactMeshConditions field to given value.

### HasNExactMeshConditions

`func (o *RareDiseasesRow) HasNExactMeshConditions() bool`

HasNExactMeshConditions returns a boolean if a field has been set.

### SetNExactMeshConditionsNil

`func (o *RareDiseasesRow) SetNExactMeshConditionsNil(b bool)`

 SetNExactMeshConditionsNil sets the value for NExactMeshConditions to be an explicit nil

### UnsetNExactMeshConditions
`func (o *RareDiseasesRow) UnsetNExactMeshConditions()`

UnsetNExactMeshConditions ensures that no value is present for NExactMeshConditions, not even an explicit nil
### GetMergesIntoConditionId

`func (o *RareDiseasesRow) GetMergesIntoConditionId() string`

GetMergesIntoConditionId returns the MergesIntoConditionId field if non-nil, zero value otherwise.

### GetMergesIntoConditionIdOk

`func (o *RareDiseasesRow) GetMergesIntoConditionIdOk() (*string, bool)`

GetMergesIntoConditionIdOk returns a tuple with the MergesIntoConditionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMergesIntoConditionId

`func (o *RareDiseasesRow) SetMergesIntoConditionId(v string)`

SetMergesIntoConditionId sets MergesIntoConditionId field to given value.

### HasMergesIntoConditionId

`func (o *RareDiseasesRow) HasMergesIntoConditionId() bool`

HasMergesIntoConditionId returns a boolean if a field has been set.

### SetMergesIntoConditionIdNil

`func (o *RareDiseasesRow) SetMergesIntoConditionIdNil(b bool)`

 SetMergesIntoConditionIdNil sets the value for MergesIntoConditionId to be an explicit nil

### UnsetMergesIntoConditionId
`func (o *RareDiseasesRow) UnsetMergesIntoConditionId()`

UnsetMergesIntoConditionId ensures that no value is present for MergesIntoConditionId, not even an explicit nil
### GetIcd10CodingState

`func (o *RareDiseasesRow) GetIcd10CodingState() string`

GetIcd10CodingState returns the Icd10CodingState field if non-nil, zero value otherwise.

### GetIcd10CodingStateOk

`func (o *RareDiseasesRow) GetIcd10CodingStateOk() (*string, bool)`

GetIcd10CodingStateOk returns a tuple with the Icd10CodingState field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIcd10CodingState

`func (o *RareDiseasesRow) SetIcd10CodingState(v string)`

SetIcd10CodingState sets Icd10CodingState field to given value.

### HasIcd10CodingState

`func (o *RareDiseasesRow) HasIcd10CodingState() bool`

HasIcd10CodingState returns a boolean if a field has been set.

### SetIcd10CodingStateNil

`func (o *RareDiseasesRow) SetIcd10CodingStateNil(b bool)`

 SetIcd10CodingStateNil sets the value for Icd10CodingState to be an explicit nil

### UnsetIcd10CodingState
`func (o *RareDiseasesRow) UnsetIcd10CodingState()`

UnsetIcd10CodingState ensures that no value is present for Icd10CodingState, not even an explicit nil
### GetIcd11CodingState

`func (o *RareDiseasesRow) GetIcd11CodingState() string`

GetIcd11CodingState returns the Icd11CodingState field if non-nil, zero value otherwise.

### GetIcd11CodingStateOk

`func (o *RareDiseasesRow) GetIcd11CodingStateOk() (*string, bool)`

GetIcd11CodingStateOk returns a tuple with the Icd11CodingState field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIcd11CodingState

`func (o *RareDiseasesRow) SetIcd11CodingState(v string)`

SetIcd11CodingState sets Icd11CodingState field to given value.

### HasIcd11CodingState

`func (o *RareDiseasesRow) HasIcd11CodingState() bool`

HasIcd11CodingState returns a boolean if a field has been set.

### SetIcd11CodingStateNil

`func (o *RareDiseasesRow) SetIcd11CodingStateNil(b bool)`

 SetIcd11CodingStateNil sets the value for Icd11CodingState to be an explicit nil

### UnsetIcd11CodingState
`func (o *RareDiseasesRow) UnsetIcd11CodingState()`

UnsetIcd11CodingState ensures that no value is present for Icd11CodingState, not even an explicit nil
### GetSourceRelease

`func (o *RareDiseasesRow) GetSourceRelease() string`

GetSourceRelease returns the SourceRelease field if non-nil, zero value otherwise.

### GetSourceReleaseOk

`func (o *RareDiseasesRow) GetSourceReleaseOk() (*string, bool)`

GetSourceReleaseOk returns a tuple with the SourceRelease field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceRelease

`func (o *RareDiseasesRow) SetSourceRelease(v string)`

SetSourceRelease sets SourceRelease field to given value.

### HasSourceRelease

`func (o *RareDiseasesRow) HasSourceRelease() bool`

HasSourceRelease returns a boolean if a field has been set.

### SetSourceReleaseNil

`func (o *RareDiseasesRow) SetSourceReleaseNil(b bool)`

 SetSourceReleaseNil sets the value for SourceRelease to be an explicit nil

### UnsetSourceRelease
`func (o *RareDiseasesRow) UnsetSourceRelease()`

UnsetSourceRelease ensures that no value is present for SourceRelease, not even an explicit nil
### GetLicenseName

`func (o *RareDiseasesRow) GetLicenseName() string`

GetLicenseName returns the LicenseName field if non-nil, zero value otherwise.

### GetLicenseNameOk

`func (o *RareDiseasesRow) GetLicenseNameOk() (*string, bool)`

GetLicenseNameOk returns a tuple with the LicenseName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLicenseName

`func (o *RareDiseasesRow) SetLicenseName(v string)`

SetLicenseName sets LicenseName field to given value.

### HasLicenseName

`func (o *RareDiseasesRow) HasLicenseName() bool`

HasLicenseName returns a boolean if a field has been set.

### SetLicenseNameNil

`func (o *RareDiseasesRow) SetLicenseNameNil(b bool)`

 SetLicenseNameNil sets the value for LicenseName to be an explicit nil

### UnsetLicenseName
`func (o *RareDiseasesRow) UnsetLicenseName()`

UnsetLicenseName ensures that no value is present for LicenseName, not even an explicit nil
### GetAttribution

`func (o *RareDiseasesRow) GetAttribution() string`

GetAttribution returns the Attribution field if non-nil, zero value otherwise.

### GetAttributionOk

`func (o *RareDiseasesRow) GetAttributionOk() (*string, bool)`

GetAttributionOk returns a tuple with the Attribution field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAttribution

`func (o *RareDiseasesRow) SetAttribution(v string)`

SetAttribution sets Attribution field to given value.

### HasAttribution

`func (o *RareDiseasesRow) HasAttribution() bool`

HasAttribution returns a boolean if a field has been set.

### SetAttributionNil

`func (o *RareDiseasesRow) SetAttributionNil(b bool)`

 SetAttributionNil sets the value for Attribution to be an explicit nil

### UnsetAttribution
`func (o *RareDiseasesRow) UnsetAttribution()`

UnsetAttribution ensures that no value is present for Attribution, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



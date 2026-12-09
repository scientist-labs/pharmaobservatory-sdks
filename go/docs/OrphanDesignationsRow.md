# OrphanDesignationsRow

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**OrphanDesignationId** | Pointer to **NullableString** | The designation key: fda: or ema: followed by the source&#39;s own identifier. One row per designation as filed by one authority. | [optional] 
**DesignatingAuthority** | Pointer to **NullableString** | The regulator that filed the designation: FDA or EMA. | [optional] 
**Jurisdiction** | Pointer to **NullableString** | The jurisdiction of the authority: United States or European Union. | [optional] 
**SourceDesignationId** | Pointer to **NullableString** | The authority&#39;s own designation id: the EU designation number for EMA, a hash of the filed fields for FDA (the FDA export carries no stable row id). | [optional] 
**MoleculeId** | Pointer to **NullableString** | The molecule key of the drug the filed product resolved to; null when the product did not resolve to a drug on the spine (the row keeps its filed text). The entry key for the drugs object type. | [optional] 
**MoleculeName** | Pointer to **NullableString** | The resolved drug&#39;s display name; null when the product did not resolve. | [optional] 
**DrugMatchTier** | Pointer to **NullableString** | How the product resolved to a drug: xref_name (the trial intervention crosswalk), unii_registry (the FDA substance registry), ambiguous (reached more than one drug, never a pick) or unresolved. | [optional] 
**ProductNameAsFiled** | Pointer to **NullableString** | The product as the regulator filed it: the generic or substance name. | [optional] 
**TradeNameAsFiled** | Pointer to **NullableString** | The trade name as filed, where the regulator files one (FDA, and EMA for a medicine that was later authorised). | [optional] 
**DesignatedConditionAsFiled** | Pointer to **NullableString** | The condition the designation covers, in the regulator&#39;s own words, never rewritten. | [optional] 
**DesignationIntent** | Pointer to **NullableString** | treatment, prevention or diagnosis, read from a leading Treatment of, Prevention of or Diagnosis of in the filed text; null otherwise. | [optional] 
**DiseaseKey** | Pointer to **NullableString** | The rare disease the condition resolved to (orpha: plus the ORPHA code); null when it did not resolve to a rare disease. | [optional] 
**DiseaseName** | Pointer to **NullableString** | The preferred name of the resolved rare disease; null when unresolved. | [optional] 
**ConditionId** | Pointer to **NullableString** | The MeSH descriptor id the condition resolved to when it reached a condition and no rare disease; null otherwise. | [optional] 
**ConditionName** | Pointer to **NullableString** | The MeSH descriptor name of condition_id. | [optional] 
**DiseaseTargetKind** | Pointer to **NullableString** | What the condition resolved to: rare_disease, condition (a MeSH condition, no rare-disease page) or none. | [optional] 
**DiseaseMatchTier** | Pointer to **NullableString** | The label the condition matched: orpha_preferred_name, orpha_synonym, condition_name, condition_synonym, ambiguous or unresolved. | [optional] 
**DiseaseMatchVariant** | Pointer to **NullableString** | The text rewrite that produced the match: exact, intent_prefix_removed, parenthetical_removed, singular, spelling, or none. | [optional] 
**StatusAsFiled** | Pointer to **NullableString** | The designation status as the regulator filed it. | [optional] 
**StatusClass** | Pointer to **NullableString** | A closed map of the filed status: designated, designated_approved, withdrawn, expired, refused (an EMA negative opinion: the designation was not granted) or other. | [optional] 
**DesignationDate** | Pointer to **NullableString** | The designation date, or for an EMA refusal the date of the refusal; null where the regulator files none. | [optional] 
**ApprovedForDesignatedUse** | Pointer to **NullableBool** | True or false where the source files whether the product holds a marketing approval for the designated use (FDA); null for EMA, whose report does not file it. A designation is not itself an approval. | [optional] 
**MarketingApprovalDate** | Pointer to **NullableString** | The earliest FDA marketing approval date filed against the designation; null otherwise. | [optional] 
**ApprovedIndicationAsFiled** | Pointer to **NullableString** | The labeled indication of the earliest FDA marketing approval filed against the designation, as filed; null otherwise. | [optional] 
**ExclusivityEndDate** | Pointer to **NullableString** | The latest FDA orphan exclusivity end date filed against the designation; null otherwise. | [optional] 
**SponsorNameAsFiled** | Pointer to **NullableString** | The sponsor as FDA filed it; null for EMA. Not resolved to an organisation. | [optional] 
**SourceUrl** | Pointer to **NullableString** | The regulator&#39;s page for the designation (EMA) or the FDA orphan designation search page (FDA). | [optional] 
**Attribution** | Pointer to **NullableString** | The source credit line the row carries wherever it is shown. | [optional] 

## Methods

### NewOrphanDesignationsRow

`func NewOrphanDesignationsRow() *OrphanDesignationsRow`

NewOrphanDesignationsRow instantiates a new OrphanDesignationsRow object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewOrphanDesignationsRowWithDefaults

`func NewOrphanDesignationsRowWithDefaults() *OrphanDesignationsRow`

NewOrphanDesignationsRowWithDefaults instantiates a new OrphanDesignationsRow object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetOrphanDesignationId

`func (o *OrphanDesignationsRow) GetOrphanDesignationId() string`

GetOrphanDesignationId returns the OrphanDesignationId field if non-nil, zero value otherwise.

### GetOrphanDesignationIdOk

`func (o *OrphanDesignationsRow) GetOrphanDesignationIdOk() (*string, bool)`

GetOrphanDesignationIdOk returns a tuple with the OrphanDesignationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrphanDesignationId

`func (o *OrphanDesignationsRow) SetOrphanDesignationId(v string)`

SetOrphanDesignationId sets OrphanDesignationId field to given value.

### HasOrphanDesignationId

`func (o *OrphanDesignationsRow) HasOrphanDesignationId() bool`

HasOrphanDesignationId returns a boolean if a field has been set.

### SetOrphanDesignationIdNil

`func (o *OrphanDesignationsRow) SetOrphanDesignationIdNil(b bool)`

 SetOrphanDesignationIdNil sets the value for OrphanDesignationId to be an explicit nil

### UnsetOrphanDesignationId
`func (o *OrphanDesignationsRow) UnsetOrphanDesignationId()`

UnsetOrphanDesignationId ensures that no value is present for OrphanDesignationId, not even an explicit nil
### GetDesignatingAuthority

`func (o *OrphanDesignationsRow) GetDesignatingAuthority() string`

GetDesignatingAuthority returns the DesignatingAuthority field if non-nil, zero value otherwise.

### GetDesignatingAuthorityOk

`func (o *OrphanDesignationsRow) GetDesignatingAuthorityOk() (*string, bool)`

GetDesignatingAuthorityOk returns a tuple with the DesignatingAuthority field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDesignatingAuthority

`func (o *OrphanDesignationsRow) SetDesignatingAuthority(v string)`

SetDesignatingAuthority sets DesignatingAuthority field to given value.

### HasDesignatingAuthority

`func (o *OrphanDesignationsRow) HasDesignatingAuthority() bool`

HasDesignatingAuthority returns a boolean if a field has been set.

### SetDesignatingAuthorityNil

`func (o *OrphanDesignationsRow) SetDesignatingAuthorityNil(b bool)`

 SetDesignatingAuthorityNil sets the value for DesignatingAuthority to be an explicit nil

### UnsetDesignatingAuthority
`func (o *OrphanDesignationsRow) UnsetDesignatingAuthority()`

UnsetDesignatingAuthority ensures that no value is present for DesignatingAuthority, not even an explicit nil
### GetJurisdiction

`func (o *OrphanDesignationsRow) GetJurisdiction() string`

GetJurisdiction returns the Jurisdiction field if non-nil, zero value otherwise.

### GetJurisdictionOk

`func (o *OrphanDesignationsRow) GetJurisdictionOk() (*string, bool)`

GetJurisdictionOk returns a tuple with the Jurisdiction field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetJurisdiction

`func (o *OrphanDesignationsRow) SetJurisdiction(v string)`

SetJurisdiction sets Jurisdiction field to given value.

### HasJurisdiction

`func (o *OrphanDesignationsRow) HasJurisdiction() bool`

HasJurisdiction returns a boolean if a field has been set.

### SetJurisdictionNil

`func (o *OrphanDesignationsRow) SetJurisdictionNil(b bool)`

 SetJurisdictionNil sets the value for Jurisdiction to be an explicit nil

### UnsetJurisdiction
`func (o *OrphanDesignationsRow) UnsetJurisdiction()`

UnsetJurisdiction ensures that no value is present for Jurisdiction, not even an explicit nil
### GetSourceDesignationId

`func (o *OrphanDesignationsRow) GetSourceDesignationId() string`

GetSourceDesignationId returns the SourceDesignationId field if non-nil, zero value otherwise.

### GetSourceDesignationIdOk

`func (o *OrphanDesignationsRow) GetSourceDesignationIdOk() (*string, bool)`

GetSourceDesignationIdOk returns a tuple with the SourceDesignationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceDesignationId

`func (o *OrphanDesignationsRow) SetSourceDesignationId(v string)`

SetSourceDesignationId sets SourceDesignationId field to given value.

### HasSourceDesignationId

`func (o *OrphanDesignationsRow) HasSourceDesignationId() bool`

HasSourceDesignationId returns a boolean if a field has been set.

### SetSourceDesignationIdNil

`func (o *OrphanDesignationsRow) SetSourceDesignationIdNil(b bool)`

 SetSourceDesignationIdNil sets the value for SourceDesignationId to be an explicit nil

### UnsetSourceDesignationId
`func (o *OrphanDesignationsRow) UnsetSourceDesignationId()`

UnsetSourceDesignationId ensures that no value is present for SourceDesignationId, not even an explicit nil
### GetMoleculeId

`func (o *OrphanDesignationsRow) GetMoleculeId() string`

GetMoleculeId returns the MoleculeId field if non-nil, zero value otherwise.

### GetMoleculeIdOk

`func (o *OrphanDesignationsRow) GetMoleculeIdOk() (*string, bool)`

GetMoleculeIdOk returns a tuple with the MoleculeId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMoleculeId

`func (o *OrphanDesignationsRow) SetMoleculeId(v string)`

SetMoleculeId sets MoleculeId field to given value.

### HasMoleculeId

`func (o *OrphanDesignationsRow) HasMoleculeId() bool`

HasMoleculeId returns a boolean if a field has been set.

### SetMoleculeIdNil

`func (o *OrphanDesignationsRow) SetMoleculeIdNil(b bool)`

 SetMoleculeIdNil sets the value for MoleculeId to be an explicit nil

### UnsetMoleculeId
`func (o *OrphanDesignationsRow) UnsetMoleculeId()`

UnsetMoleculeId ensures that no value is present for MoleculeId, not even an explicit nil
### GetMoleculeName

`func (o *OrphanDesignationsRow) GetMoleculeName() string`

GetMoleculeName returns the MoleculeName field if non-nil, zero value otherwise.

### GetMoleculeNameOk

`func (o *OrphanDesignationsRow) GetMoleculeNameOk() (*string, bool)`

GetMoleculeNameOk returns a tuple with the MoleculeName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMoleculeName

`func (o *OrphanDesignationsRow) SetMoleculeName(v string)`

SetMoleculeName sets MoleculeName field to given value.

### HasMoleculeName

`func (o *OrphanDesignationsRow) HasMoleculeName() bool`

HasMoleculeName returns a boolean if a field has been set.

### SetMoleculeNameNil

`func (o *OrphanDesignationsRow) SetMoleculeNameNil(b bool)`

 SetMoleculeNameNil sets the value for MoleculeName to be an explicit nil

### UnsetMoleculeName
`func (o *OrphanDesignationsRow) UnsetMoleculeName()`

UnsetMoleculeName ensures that no value is present for MoleculeName, not even an explicit nil
### GetDrugMatchTier

`func (o *OrphanDesignationsRow) GetDrugMatchTier() string`

GetDrugMatchTier returns the DrugMatchTier field if non-nil, zero value otherwise.

### GetDrugMatchTierOk

`func (o *OrphanDesignationsRow) GetDrugMatchTierOk() (*string, bool)`

GetDrugMatchTierOk returns a tuple with the DrugMatchTier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDrugMatchTier

`func (o *OrphanDesignationsRow) SetDrugMatchTier(v string)`

SetDrugMatchTier sets DrugMatchTier field to given value.

### HasDrugMatchTier

`func (o *OrphanDesignationsRow) HasDrugMatchTier() bool`

HasDrugMatchTier returns a boolean if a field has been set.

### SetDrugMatchTierNil

`func (o *OrphanDesignationsRow) SetDrugMatchTierNil(b bool)`

 SetDrugMatchTierNil sets the value for DrugMatchTier to be an explicit nil

### UnsetDrugMatchTier
`func (o *OrphanDesignationsRow) UnsetDrugMatchTier()`

UnsetDrugMatchTier ensures that no value is present for DrugMatchTier, not even an explicit nil
### GetProductNameAsFiled

`func (o *OrphanDesignationsRow) GetProductNameAsFiled() string`

GetProductNameAsFiled returns the ProductNameAsFiled field if non-nil, zero value otherwise.

### GetProductNameAsFiledOk

`func (o *OrphanDesignationsRow) GetProductNameAsFiledOk() (*string, bool)`

GetProductNameAsFiledOk returns a tuple with the ProductNameAsFiled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProductNameAsFiled

`func (o *OrphanDesignationsRow) SetProductNameAsFiled(v string)`

SetProductNameAsFiled sets ProductNameAsFiled field to given value.

### HasProductNameAsFiled

`func (o *OrphanDesignationsRow) HasProductNameAsFiled() bool`

HasProductNameAsFiled returns a boolean if a field has been set.

### SetProductNameAsFiledNil

`func (o *OrphanDesignationsRow) SetProductNameAsFiledNil(b bool)`

 SetProductNameAsFiledNil sets the value for ProductNameAsFiled to be an explicit nil

### UnsetProductNameAsFiled
`func (o *OrphanDesignationsRow) UnsetProductNameAsFiled()`

UnsetProductNameAsFiled ensures that no value is present for ProductNameAsFiled, not even an explicit nil
### GetTradeNameAsFiled

`func (o *OrphanDesignationsRow) GetTradeNameAsFiled() string`

GetTradeNameAsFiled returns the TradeNameAsFiled field if non-nil, zero value otherwise.

### GetTradeNameAsFiledOk

`func (o *OrphanDesignationsRow) GetTradeNameAsFiledOk() (*string, bool)`

GetTradeNameAsFiledOk returns a tuple with the TradeNameAsFiled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTradeNameAsFiled

`func (o *OrphanDesignationsRow) SetTradeNameAsFiled(v string)`

SetTradeNameAsFiled sets TradeNameAsFiled field to given value.

### HasTradeNameAsFiled

`func (o *OrphanDesignationsRow) HasTradeNameAsFiled() bool`

HasTradeNameAsFiled returns a boolean if a field has been set.

### SetTradeNameAsFiledNil

`func (o *OrphanDesignationsRow) SetTradeNameAsFiledNil(b bool)`

 SetTradeNameAsFiledNil sets the value for TradeNameAsFiled to be an explicit nil

### UnsetTradeNameAsFiled
`func (o *OrphanDesignationsRow) UnsetTradeNameAsFiled()`

UnsetTradeNameAsFiled ensures that no value is present for TradeNameAsFiled, not even an explicit nil
### GetDesignatedConditionAsFiled

`func (o *OrphanDesignationsRow) GetDesignatedConditionAsFiled() string`

GetDesignatedConditionAsFiled returns the DesignatedConditionAsFiled field if non-nil, zero value otherwise.

### GetDesignatedConditionAsFiledOk

`func (o *OrphanDesignationsRow) GetDesignatedConditionAsFiledOk() (*string, bool)`

GetDesignatedConditionAsFiledOk returns a tuple with the DesignatedConditionAsFiled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDesignatedConditionAsFiled

`func (o *OrphanDesignationsRow) SetDesignatedConditionAsFiled(v string)`

SetDesignatedConditionAsFiled sets DesignatedConditionAsFiled field to given value.

### HasDesignatedConditionAsFiled

`func (o *OrphanDesignationsRow) HasDesignatedConditionAsFiled() bool`

HasDesignatedConditionAsFiled returns a boolean if a field has been set.

### SetDesignatedConditionAsFiledNil

`func (o *OrphanDesignationsRow) SetDesignatedConditionAsFiledNil(b bool)`

 SetDesignatedConditionAsFiledNil sets the value for DesignatedConditionAsFiled to be an explicit nil

### UnsetDesignatedConditionAsFiled
`func (o *OrphanDesignationsRow) UnsetDesignatedConditionAsFiled()`

UnsetDesignatedConditionAsFiled ensures that no value is present for DesignatedConditionAsFiled, not even an explicit nil
### GetDesignationIntent

`func (o *OrphanDesignationsRow) GetDesignationIntent() string`

GetDesignationIntent returns the DesignationIntent field if non-nil, zero value otherwise.

### GetDesignationIntentOk

`func (o *OrphanDesignationsRow) GetDesignationIntentOk() (*string, bool)`

GetDesignationIntentOk returns a tuple with the DesignationIntent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDesignationIntent

`func (o *OrphanDesignationsRow) SetDesignationIntent(v string)`

SetDesignationIntent sets DesignationIntent field to given value.

### HasDesignationIntent

`func (o *OrphanDesignationsRow) HasDesignationIntent() bool`

HasDesignationIntent returns a boolean if a field has been set.

### SetDesignationIntentNil

`func (o *OrphanDesignationsRow) SetDesignationIntentNil(b bool)`

 SetDesignationIntentNil sets the value for DesignationIntent to be an explicit nil

### UnsetDesignationIntent
`func (o *OrphanDesignationsRow) UnsetDesignationIntent()`

UnsetDesignationIntent ensures that no value is present for DesignationIntent, not even an explicit nil
### GetDiseaseKey

`func (o *OrphanDesignationsRow) GetDiseaseKey() string`

GetDiseaseKey returns the DiseaseKey field if non-nil, zero value otherwise.

### GetDiseaseKeyOk

`func (o *OrphanDesignationsRow) GetDiseaseKeyOk() (*string, bool)`

GetDiseaseKeyOk returns a tuple with the DiseaseKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDiseaseKey

`func (o *OrphanDesignationsRow) SetDiseaseKey(v string)`

SetDiseaseKey sets DiseaseKey field to given value.

### HasDiseaseKey

`func (o *OrphanDesignationsRow) HasDiseaseKey() bool`

HasDiseaseKey returns a boolean if a field has been set.

### SetDiseaseKeyNil

`func (o *OrphanDesignationsRow) SetDiseaseKeyNil(b bool)`

 SetDiseaseKeyNil sets the value for DiseaseKey to be an explicit nil

### UnsetDiseaseKey
`func (o *OrphanDesignationsRow) UnsetDiseaseKey()`

UnsetDiseaseKey ensures that no value is present for DiseaseKey, not even an explicit nil
### GetDiseaseName

`func (o *OrphanDesignationsRow) GetDiseaseName() string`

GetDiseaseName returns the DiseaseName field if non-nil, zero value otherwise.

### GetDiseaseNameOk

`func (o *OrphanDesignationsRow) GetDiseaseNameOk() (*string, bool)`

GetDiseaseNameOk returns a tuple with the DiseaseName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDiseaseName

`func (o *OrphanDesignationsRow) SetDiseaseName(v string)`

SetDiseaseName sets DiseaseName field to given value.

### HasDiseaseName

`func (o *OrphanDesignationsRow) HasDiseaseName() bool`

HasDiseaseName returns a boolean if a field has been set.

### SetDiseaseNameNil

`func (o *OrphanDesignationsRow) SetDiseaseNameNil(b bool)`

 SetDiseaseNameNil sets the value for DiseaseName to be an explicit nil

### UnsetDiseaseName
`func (o *OrphanDesignationsRow) UnsetDiseaseName()`

UnsetDiseaseName ensures that no value is present for DiseaseName, not even an explicit nil
### GetConditionId

`func (o *OrphanDesignationsRow) GetConditionId() string`

GetConditionId returns the ConditionId field if non-nil, zero value otherwise.

### GetConditionIdOk

`func (o *OrphanDesignationsRow) GetConditionIdOk() (*string, bool)`

GetConditionIdOk returns a tuple with the ConditionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConditionId

`func (o *OrphanDesignationsRow) SetConditionId(v string)`

SetConditionId sets ConditionId field to given value.

### HasConditionId

`func (o *OrphanDesignationsRow) HasConditionId() bool`

HasConditionId returns a boolean if a field has been set.

### SetConditionIdNil

`func (o *OrphanDesignationsRow) SetConditionIdNil(b bool)`

 SetConditionIdNil sets the value for ConditionId to be an explicit nil

### UnsetConditionId
`func (o *OrphanDesignationsRow) UnsetConditionId()`

UnsetConditionId ensures that no value is present for ConditionId, not even an explicit nil
### GetConditionName

`func (o *OrphanDesignationsRow) GetConditionName() string`

GetConditionName returns the ConditionName field if non-nil, zero value otherwise.

### GetConditionNameOk

`func (o *OrphanDesignationsRow) GetConditionNameOk() (*string, bool)`

GetConditionNameOk returns a tuple with the ConditionName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConditionName

`func (o *OrphanDesignationsRow) SetConditionName(v string)`

SetConditionName sets ConditionName field to given value.

### HasConditionName

`func (o *OrphanDesignationsRow) HasConditionName() bool`

HasConditionName returns a boolean if a field has been set.

### SetConditionNameNil

`func (o *OrphanDesignationsRow) SetConditionNameNil(b bool)`

 SetConditionNameNil sets the value for ConditionName to be an explicit nil

### UnsetConditionName
`func (o *OrphanDesignationsRow) UnsetConditionName()`

UnsetConditionName ensures that no value is present for ConditionName, not even an explicit nil
### GetDiseaseTargetKind

`func (o *OrphanDesignationsRow) GetDiseaseTargetKind() string`

GetDiseaseTargetKind returns the DiseaseTargetKind field if non-nil, zero value otherwise.

### GetDiseaseTargetKindOk

`func (o *OrphanDesignationsRow) GetDiseaseTargetKindOk() (*string, bool)`

GetDiseaseTargetKindOk returns a tuple with the DiseaseTargetKind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDiseaseTargetKind

`func (o *OrphanDesignationsRow) SetDiseaseTargetKind(v string)`

SetDiseaseTargetKind sets DiseaseTargetKind field to given value.

### HasDiseaseTargetKind

`func (o *OrphanDesignationsRow) HasDiseaseTargetKind() bool`

HasDiseaseTargetKind returns a boolean if a field has been set.

### SetDiseaseTargetKindNil

`func (o *OrphanDesignationsRow) SetDiseaseTargetKindNil(b bool)`

 SetDiseaseTargetKindNil sets the value for DiseaseTargetKind to be an explicit nil

### UnsetDiseaseTargetKind
`func (o *OrphanDesignationsRow) UnsetDiseaseTargetKind()`

UnsetDiseaseTargetKind ensures that no value is present for DiseaseTargetKind, not even an explicit nil
### GetDiseaseMatchTier

`func (o *OrphanDesignationsRow) GetDiseaseMatchTier() string`

GetDiseaseMatchTier returns the DiseaseMatchTier field if non-nil, zero value otherwise.

### GetDiseaseMatchTierOk

`func (o *OrphanDesignationsRow) GetDiseaseMatchTierOk() (*string, bool)`

GetDiseaseMatchTierOk returns a tuple with the DiseaseMatchTier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDiseaseMatchTier

`func (o *OrphanDesignationsRow) SetDiseaseMatchTier(v string)`

SetDiseaseMatchTier sets DiseaseMatchTier field to given value.

### HasDiseaseMatchTier

`func (o *OrphanDesignationsRow) HasDiseaseMatchTier() bool`

HasDiseaseMatchTier returns a boolean if a field has been set.

### SetDiseaseMatchTierNil

`func (o *OrphanDesignationsRow) SetDiseaseMatchTierNil(b bool)`

 SetDiseaseMatchTierNil sets the value for DiseaseMatchTier to be an explicit nil

### UnsetDiseaseMatchTier
`func (o *OrphanDesignationsRow) UnsetDiseaseMatchTier()`

UnsetDiseaseMatchTier ensures that no value is present for DiseaseMatchTier, not even an explicit nil
### GetDiseaseMatchVariant

`func (o *OrphanDesignationsRow) GetDiseaseMatchVariant() string`

GetDiseaseMatchVariant returns the DiseaseMatchVariant field if non-nil, zero value otherwise.

### GetDiseaseMatchVariantOk

`func (o *OrphanDesignationsRow) GetDiseaseMatchVariantOk() (*string, bool)`

GetDiseaseMatchVariantOk returns a tuple with the DiseaseMatchVariant field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDiseaseMatchVariant

`func (o *OrphanDesignationsRow) SetDiseaseMatchVariant(v string)`

SetDiseaseMatchVariant sets DiseaseMatchVariant field to given value.

### HasDiseaseMatchVariant

`func (o *OrphanDesignationsRow) HasDiseaseMatchVariant() bool`

HasDiseaseMatchVariant returns a boolean if a field has been set.

### SetDiseaseMatchVariantNil

`func (o *OrphanDesignationsRow) SetDiseaseMatchVariantNil(b bool)`

 SetDiseaseMatchVariantNil sets the value for DiseaseMatchVariant to be an explicit nil

### UnsetDiseaseMatchVariant
`func (o *OrphanDesignationsRow) UnsetDiseaseMatchVariant()`

UnsetDiseaseMatchVariant ensures that no value is present for DiseaseMatchVariant, not even an explicit nil
### GetStatusAsFiled

`func (o *OrphanDesignationsRow) GetStatusAsFiled() string`

GetStatusAsFiled returns the StatusAsFiled field if non-nil, zero value otherwise.

### GetStatusAsFiledOk

`func (o *OrphanDesignationsRow) GetStatusAsFiledOk() (*string, bool)`

GetStatusAsFiledOk returns a tuple with the StatusAsFiled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatusAsFiled

`func (o *OrphanDesignationsRow) SetStatusAsFiled(v string)`

SetStatusAsFiled sets StatusAsFiled field to given value.

### HasStatusAsFiled

`func (o *OrphanDesignationsRow) HasStatusAsFiled() bool`

HasStatusAsFiled returns a boolean if a field has been set.

### SetStatusAsFiledNil

`func (o *OrphanDesignationsRow) SetStatusAsFiledNil(b bool)`

 SetStatusAsFiledNil sets the value for StatusAsFiled to be an explicit nil

### UnsetStatusAsFiled
`func (o *OrphanDesignationsRow) UnsetStatusAsFiled()`

UnsetStatusAsFiled ensures that no value is present for StatusAsFiled, not even an explicit nil
### GetStatusClass

`func (o *OrphanDesignationsRow) GetStatusClass() string`

GetStatusClass returns the StatusClass field if non-nil, zero value otherwise.

### GetStatusClassOk

`func (o *OrphanDesignationsRow) GetStatusClassOk() (*string, bool)`

GetStatusClassOk returns a tuple with the StatusClass field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatusClass

`func (o *OrphanDesignationsRow) SetStatusClass(v string)`

SetStatusClass sets StatusClass field to given value.

### HasStatusClass

`func (o *OrphanDesignationsRow) HasStatusClass() bool`

HasStatusClass returns a boolean if a field has been set.

### SetStatusClassNil

`func (o *OrphanDesignationsRow) SetStatusClassNil(b bool)`

 SetStatusClassNil sets the value for StatusClass to be an explicit nil

### UnsetStatusClass
`func (o *OrphanDesignationsRow) UnsetStatusClass()`

UnsetStatusClass ensures that no value is present for StatusClass, not even an explicit nil
### GetDesignationDate

`func (o *OrphanDesignationsRow) GetDesignationDate() string`

GetDesignationDate returns the DesignationDate field if non-nil, zero value otherwise.

### GetDesignationDateOk

`func (o *OrphanDesignationsRow) GetDesignationDateOk() (*string, bool)`

GetDesignationDateOk returns a tuple with the DesignationDate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDesignationDate

`func (o *OrphanDesignationsRow) SetDesignationDate(v string)`

SetDesignationDate sets DesignationDate field to given value.

### HasDesignationDate

`func (o *OrphanDesignationsRow) HasDesignationDate() bool`

HasDesignationDate returns a boolean if a field has been set.

### SetDesignationDateNil

`func (o *OrphanDesignationsRow) SetDesignationDateNil(b bool)`

 SetDesignationDateNil sets the value for DesignationDate to be an explicit nil

### UnsetDesignationDate
`func (o *OrphanDesignationsRow) UnsetDesignationDate()`

UnsetDesignationDate ensures that no value is present for DesignationDate, not even an explicit nil
### GetApprovedForDesignatedUse

`func (o *OrphanDesignationsRow) GetApprovedForDesignatedUse() bool`

GetApprovedForDesignatedUse returns the ApprovedForDesignatedUse field if non-nil, zero value otherwise.

### GetApprovedForDesignatedUseOk

`func (o *OrphanDesignationsRow) GetApprovedForDesignatedUseOk() (*bool, bool)`

GetApprovedForDesignatedUseOk returns a tuple with the ApprovedForDesignatedUse field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApprovedForDesignatedUse

`func (o *OrphanDesignationsRow) SetApprovedForDesignatedUse(v bool)`

SetApprovedForDesignatedUse sets ApprovedForDesignatedUse field to given value.

### HasApprovedForDesignatedUse

`func (o *OrphanDesignationsRow) HasApprovedForDesignatedUse() bool`

HasApprovedForDesignatedUse returns a boolean if a field has been set.

### SetApprovedForDesignatedUseNil

`func (o *OrphanDesignationsRow) SetApprovedForDesignatedUseNil(b bool)`

 SetApprovedForDesignatedUseNil sets the value for ApprovedForDesignatedUse to be an explicit nil

### UnsetApprovedForDesignatedUse
`func (o *OrphanDesignationsRow) UnsetApprovedForDesignatedUse()`

UnsetApprovedForDesignatedUse ensures that no value is present for ApprovedForDesignatedUse, not even an explicit nil
### GetMarketingApprovalDate

`func (o *OrphanDesignationsRow) GetMarketingApprovalDate() string`

GetMarketingApprovalDate returns the MarketingApprovalDate field if non-nil, zero value otherwise.

### GetMarketingApprovalDateOk

`func (o *OrphanDesignationsRow) GetMarketingApprovalDateOk() (*string, bool)`

GetMarketingApprovalDateOk returns a tuple with the MarketingApprovalDate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMarketingApprovalDate

`func (o *OrphanDesignationsRow) SetMarketingApprovalDate(v string)`

SetMarketingApprovalDate sets MarketingApprovalDate field to given value.

### HasMarketingApprovalDate

`func (o *OrphanDesignationsRow) HasMarketingApprovalDate() bool`

HasMarketingApprovalDate returns a boolean if a field has been set.

### SetMarketingApprovalDateNil

`func (o *OrphanDesignationsRow) SetMarketingApprovalDateNil(b bool)`

 SetMarketingApprovalDateNil sets the value for MarketingApprovalDate to be an explicit nil

### UnsetMarketingApprovalDate
`func (o *OrphanDesignationsRow) UnsetMarketingApprovalDate()`

UnsetMarketingApprovalDate ensures that no value is present for MarketingApprovalDate, not even an explicit nil
### GetApprovedIndicationAsFiled

`func (o *OrphanDesignationsRow) GetApprovedIndicationAsFiled() string`

GetApprovedIndicationAsFiled returns the ApprovedIndicationAsFiled field if non-nil, zero value otherwise.

### GetApprovedIndicationAsFiledOk

`func (o *OrphanDesignationsRow) GetApprovedIndicationAsFiledOk() (*string, bool)`

GetApprovedIndicationAsFiledOk returns a tuple with the ApprovedIndicationAsFiled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApprovedIndicationAsFiled

`func (o *OrphanDesignationsRow) SetApprovedIndicationAsFiled(v string)`

SetApprovedIndicationAsFiled sets ApprovedIndicationAsFiled field to given value.

### HasApprovedIndicationAsFiled

`func (o *OrphanDesignationsRow) HasApprovedIndicationAsFiled() bool`

HasApprovedIndicationAsFiled returns a boolean if a field has been set.

### SetApprovedIndicationAsFiledNil

`func (o *OrphanDesignationsRow) SetApprovedIndicationAsFiledNil(b bool)`

 SetApprovedIndicationAsFiledNil sets the value for ApprovedIndicationAsFiled to be an explicit nil

### UnsetApprovedIndicationAsFiled
`func (o *OrphanDesignationsRow) UnsetApprovedIndicationAsFiled()`

UnsetApprovedIndicationAsFiled ensures that no value is present for ApprovedIndicationAsFiled, not even an explicit nil
### GetExclusivityEndDate

`func (o *OrphanDesignationsRow) GetExclusivityEndDate() string`

GetExclusivityEndDate returns the ExclusivityEndDate field if non-nil, zero value otherwise.

### GetExclusivityEndDateOk

`func (o *OrphanDesignationsRow) GetExclusivityEndDateOk() (*string, bool)`

GetExclusivityEndDateOk returns a tuple with the ExclusivityEndDate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExclusivityEndDate

`func (o *OrphanDesignationsRow) SetExclusivityEndDate(v string)`

SetExclusivityEndDate sets ExclusivityEndDate field to given value.

### HasExclusivityEndDate

`func (o *OrphanDesignationsRow) HasExclusivityEndDate() bool`

HasExclusivityEndDate returns a boolean if a field has been set.

### SetExclusivityEndDateNil

`func (o *OrphanDesignationsRow) SetExclusivityEndDateNil(b bool)`

 SetExclusivityEndDateNil sets the value for ExclusivityEndDate to be an explicit nil

### UnsetExclusivityEndDate
`func (o *OrphanDesignationsRow) UnsetExclusivityEndDate()`

UnsetExclusivityEndDate ensures that no value is present for ExclusivityEndDate, not even an explicit nil
### GetSponsorNameAsFiled

`func (o *OrphanDesignationsRow) GetSponsorNameAsFiled() string`

GetSponsorNameAsFiled returns the SponsorNameAsFiled field if non-nil, zero value otherwise.

### GetSponsorNameAsFiledOk

`func (o *OrphanDesignationsRow) GetSponsorNameAsFiledOk() (*string, bool)`

GetSponsorNameAsFiledOk returns a tuple with the SponsorNameAsFiled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSponsorNameAsFiled

`func (o *OrphanDesignationsRow) SetSponsorNameAsFiled(v string)`

SetSponsorNameAsFiled sets SponsorNameAsFiled field to given value.

### HasSponsorNameAsFiled

`func (o *OrphanDesignationsRow) HasSponsorNameAsFiled() bool`

HasSponsorNameAsFiled returns a boolean if a field has been set.

### SetSponsorNameAsFiledNil

`func (o *OrphanDesignationsRow) SetSponsorNameAsFiledNil(b bool)`

 SetSponsorNameAsFiledNil sets the value for SponsorNameAsFiled to be an explicit nil

### UnsetSponsorNameAsFiled
`func (o *OrphanDesignationsRow) UnsetSponsorNameAsFiled()`

UnsetSponsorNameAsFiled ensures that no value is present for SponsorNameAsFiled, not even an explicit nil
### GetSourceUrl

`func (o *OrphanDesignationsRow) GetSourceUrl() string`

GetSourceUrl returns the SourceUrl field if non-nil, zero value otherwise.

### GetSourceUrlOk

`func (o *OrphanDesignationsRow) GetSourceUrlOk() (*string, bool)`

GetSourceUrlOk returns a tuple with the SourceUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceUrl

`func (o *OrphanDesignationsRow) SetSourceUrl(v string)`

SetSourceUrl sets SourceUrl field to given value.

### HasSourceUrl

`func (o *OrphanDesignationsRow) HasSourceUrl() bool`

HasSourceUrl returns a boolean if a field has been set.

### SetSourceUrlNil

`func (o *OrphanDesignationsRow) SetSourceUrlNil(b bool)`

 SetSourceUrlNil sets the value for SourceUrl to be an explicit nil

### UnsetSourceUrl
`func (o *OrphanDesignationsRow) UnsetSourceUrl()`

UnsetSourceUrl ensures that no value is present for SourceUrl, not even an explicit nil
### GetAttribution

`func (o *OrphanDesignationsRow) GetAttribution() string`

GetAttribution returns the Attribution field if non-nil, zero value otherwise.

### GetAttributionOk

`func (o *OrphanDesignationsRow) GetAttributionOk() (*string, bool)`

GetAttributionOk returns a tuple with the Attribution field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAttribution

`func (o *OrphanDesignationsRow) SetAttribution(v string)`

SetAttribution sets Attribution field to given value.

### HasAttribution

`func (o *OrphanDesignationsRow) HasAttribution() bool`

HasAttribution returns a boolean if a field has been set.

### SetAttributionNil

`func (o *OrphanDesignationsRow) SetAttributionNil(b bool)`

 SetAttributionNil sets the value for Attribution to be an explicit nil

### UnsetAttribution
`func (o *OrphanDesignationsRow) UnsetAttribution()`

UnsetAttribution ensures that no value is present for Attribution, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# RareDiseaseFamilyMembersRow

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**FamilyMemberId** | Pointer to **NullableString** | The identifier of the (family, disease) pair. | [optional] 
**OrphaCode** | Pointer to **NullableString** | The ORPHA code of the member disease. The entry key of the rare_diseases object type. | [optional] 
**FamilyId** | Pointer to **NullableString** | The MONDO identifier of the family, the key of rare_disease_families. | [optional] 
**FamilyName** | Pointer to **NullableString** | The family&#39;s name as MONDO files it. | [optional] 
**PreferredName** | Pointer to **NullableString** | The member disease&#39;s preferred English name. | [optional] 
**ConceptType** | Pointer to **NullableString** | What kind of Orphanet concept the member is (group, disease or subtype); null when the source gives none. | [optional] 
**MinDistance** | Pointer to **NullableInt32** | How far below the family the disease sits, at least 1. | [optional] 
**MembershipBasis** | Pointer to **NullableString** | How the disease reaches the family: mondo_exact (its own Exact MONDO term is below the family) or ordo_parent (it has no such term, and the nearest Orphanet parent that has one is below the family). | [optional] 
**IsPrimaryFamily** | Pointer to **NullableBool** | True for the one family of this disease its page links to (see the dataset notes for the rule). | [optional] 
**OnsetLabels** | Pointer to **[]string** | The ages of onset Orphanet states for the disease, in life-stage order; null when it states none. | [optional] 
**InheritanceLabels** | Pointer to **[]string** | The inheritance modes Orphanet states for the disease; null when it states none. | [optional] 
**ClassificationLabel** | Pointer to **NullableString** | Orphanet&#39;s broad classification of the disease (its preferential parent in the Orphanet linearisation); null when it has none. | [optional] 
**ClassificationOrphaCode** | Pointer to **NullableString** | The ORPHA code of the classification concept. | [optional] 
**SourceRelease** | Pointer to **NullableString** | The MONDO release the membership was read from. | [optional] 
**SourceUrl** | Pointer to **NullableString** | The URL of the MONDO source the row was read from. | [optional] 
**LicenseName** | Pointer to **NullableString** | The licence of the MONDO release. | [optional] 
**Attribution** | Pointer to **NullableString** | The attribution line the sources require; quote it with any figure taken from the row. | [optional] 
**Trials** | Pointer to **NullableInt64** | The clinical trials whose own condition list names the disease under an exact mapping: the figure the disease page and the family page print, and the paid MCP tool returns. Null when the disease has no exact mapping or no trials figure, so it differs from rare_diseases.n_trials_exact_direct, which is 0 for such a disease; 0 here means an exact mapping that reaches no trial. Count within this column only. | [optional] 

## Methods

### NewRareDiseaseFamilyMembersRow

`func NewRareDiseaseFamilyMembersRow() *RareDiseaseFamilyMembersRow`

NewRareDiseaseFamilyMembersRow instantiates a new RareDiseaseFamilyMembersRow object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewRareDiseaseFamilyMembersRowWithDefaults

`func NewRareDiseaseFamilyMembersRowWithDefaults() *RareDiseaseFamilyMembersRow`

NewRareDiseaseFamilyMembersRowWithDefaults instantiates a new RareDiseaseFamilyMembersRow object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetFamilyMemberId

`func (o *RareDiseaseFamilyMembersRow) GetFamilyMemberId() string`

GetFamilyMemberId returns the FamilyMemberId field if non-nil, zero value otherwise.

### GetFamilyMemberIdOk

`func (o *RareDiseaseFamilyMembersRow) GetFamilyMemberIdOk() (*string, bool)`

GetFamilyMemberIdOk returns a tuple with the FamilyMemberId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFamilyMemberId

`func (o *RareDiseaseFamilyMembersRow) SetFamilyMemberId(v string)`

SetFamilyMemberId sets FamilyMemberId field to given value.

### HasFamilyMemberId

`func (o *RareDiseaseFamilyMembersRow) HasFamilyMemberId() bool`

HasFamilyMemberId returns a boolean if a field has been set.

### SetFamilyMemberIdNil

`func (o *RareDiseaseFamilyMembersRow) SetFamilyMemberIdNil(b bool)`

 SetFamilyMemberIdNil sets the value for FamilyMemberId to be an explicit nil

### UnsetFamilyMemberId
`func (o *RareDiseaseFamilyMembersRow) UnsetFamilyMemberId()`

UnsetFamilyMemberId ensures that no value is present for FamilyMemberId, not even an explicit nil
### GetOrphaCode

`func (o *RareDiseaseFamilyMembersRow) GetOrphaCode() string`

GetOrphaCode returns the OrphaCode field if non-nil, zero value otherwise.

### GetOrphaCodeOk

`func (o *RareDiseaseFamilyMembersRow) GetOrphaCodeOk() (*string, bool)`

GetOrphaCodeOk returns a tuple with the OrphaCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrphaCode

`func (o *RareDiseaseFamilyMembersRow) SetOrphaCode(v string)`

SetOrphaCode sets OrphaCode field to given value.

### HasOrphaCode

`func (o *RareDiseaseFamilyMembersRow) HasOrphaCode() bool`

HasOrphaCode returns a boolean if a field has been set.

### SetOrphaCodeNil

`func (o *RareDiseaseFamilyMembersRow) SetOrphaCodeNil(b bool)`

 SetOrphaCodeNil sets the value for OrphaCode to be an explicit nil

### UnsetOrphaCode
`func (o *RareDiseaseFamilyMembersRow) UnsetOrphaCode()`

UnsetOrphaCode ensures that no value is present for OrphaCode, not even an explicit nil
### GetFamilyId

`func (o *RareDiseaseFamilyMembersRow) GetFamilyId() string`

GetFamilyId returns the FamilyId field if non-nil, zero value otherwise.

### GetFamilyIdOk

`func (o *RareDiseaseFamilyMembersRow) GetFamilyIdOk() (*string, bool)`

GetFamilyIdOk returns a tuple with the FamilyId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFamilyId

`func (o *RareDiseaseFamilyMembersRow) SetFamilyId(v string)`

SetFamilyId sets FamilyId field to given value.

### HasFamilyId

`func (o *RareDiseaseFamilyMembersRow) HasFamilyId() bool`

HasFamilyId returns a boolean if a field has been set.

### SetFamilyIdNil

`func (o *RareDiseaseFamilyMembersRow) SetFamilyIdNil(b bool)`

 SetFamilyIdNil sets the value for FamilyId to be an explicit nil

### UnsetFamilyId
`func (o *RareDiseaseFamilyMembersRow) UnsetFamilyId()`

UnsetFamilyId ensures that no value is present for FamilyId, not even an explicit nil
### GetFamilyName

`func (o *RareDiseaseFamilyMembersRow) GetFamilyName() string`

GetFamilyName returns the FamilyName field if non-nil, zero value otherwise.

### GetFamilyNameOk

`func (o *RareDiseaseFamilyMembersRow) GetFamilyNameOk() (*string, bool)`

GetFamilyNameOk returns a tuple with the FamilyName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFamilyName

`func (o *RareDiseaseFamilyMembersRow) SetFamilyName(v string)`

SetFamilyName sets FamilyName field to given value.

### HasFamilyName

`func (o *RareDiseaseFamilyMembersRow) HasFamilyName() bool`

HasFamilyName returns a boolean if a field has been set.

### SetFamilyNameNil

`func (o *RareDiseaseFamilyMembersRow) SetFamilyNameNil(b bool)`

 SetFamilyNameNil sets the value for FamilyName to be an explicit nil

### UnsetFamilyName
`func (o *RareDiseaseFamilyMembersRow) UnsetFamilyName()`

UnsetFamilyName ensures that no value is present for FamilyName, not even an explicit nil
### GetPreferredName

`func (o *RareDiseaseFamilyMembersRow) GetPreferredName() string`

GetPreferredName returns the PreferredName field if non-nil, zero value otherwise.

### GetPreferredNameOk

`func (o *RareDiseaseFamilyMembersRow) GetPreferredNameOk() (*string, bool)`

GetPreferredNameOk returns a tuple with the PreferredName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreferredName

`func (o *RareDiseaseFamilyMembersRow) SetPreferredName(v string)`

SetPreferredName sets PreferredName field to given value.

### HasPreferredName

`func (o *RareDiseaseFamilyMembersRow) HasPreferredName() bool`

HasPreferredName returns a boolean if a field has been set.

### SetPreferredNameNil

`func (o *RareDiseaseFamilyMembersRow) SetPreferredNameNil(b bool)`

 SetPreferredNameNil sets the value for PreferredName to be an explicit nil

### UnsetPreferredName
`func (o *RareDiseaseFamilyMembersRow) UnsetPreferredName()`

UnsetPreferredName ensures that no value is present for PreferredName, not even an explicit nil
### GetConceptType

`func (o *RareDiseaseFamilyMembersRow) GetConceptType() string`

GetConceptType returns the ConceptType field if non-nil, zero value otherwise.

### GetConceptTypeOk

`func (o *RareDiseaseFamilyMembersRow) GetConceptTypeOk() (*string, bool)`

GetConceptTypeOk returns a tuple with the ConceptType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConceptType

`func (o *RareDiseaseFamilyMembersRow) SetConceptType(v string)`

SetConceptType sets ConceptType field to given value.

### HasConceptType

`func (o *RareDiseaseFamilyMembersRow) HasConceptType() bool`

HasConceptType returns a boolean if a field has been set.

### SetConceptTypeNil

`func (o *RareDiseaseFamilyMembersRow) SetConceptTypeNil(b bool)`

 SetConceptTypeNil sets the value for ConceptType to be an explicit nil

### UnsetConceptType
`func (o *RareDiseaseFamilyMembersRow) UnsetConceptType()`

UnsetConceptType ensures that no value is present for ConceptType, not even an explicit nil
### GetMinDistance

`func (o *RareDiseaseFamilyMembersRow) GetMinDistance() int32`

GetMinDistance returns the MinDistance field if non-nil, zero value otherwise.

### GetMinDistanceOk

`func (o *RareDiseaseFamilyMembersRow) GetMinDistanceOk() (*int32, bool)`

GetMinDistanceOk returns a tuple with the MinDistance field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMinDistance

`func (o *RareDiseaseFamilyMembersRow) SetMinDistance(v int32)`

SetMinDistance sets MinDistance field to given value.

### HasMinDistance

`func (o *RareDiseaseFamilyMembersRow) HasMinDistance() bool`

HasMinDistance returns a boolean if a field has been set.

### SetMinDistanceNil

`func (o *RareDiseaseFamilyMembersRow) SetMinDistanceNil(b bool)`

 SetMinDistanceNil sets the value for MinDistance to be an explicit nil

### UnsetMinDistance
`func (o *RareDiseaseFamilyMembersRow) UnsetMinDistance()`

UnsetMinDistance ensures that no value is present for MinDistance, not even an explicit nil
### GetMembershipBasis

`func (o *RareDiseaseFamilyMembersRow) GetMembershipBasis() string`

GetMembershipBasis returns the MembershipBasis field if non-nil, zero value otherwise.

### GetMembershipBasisOk

`func (o *RareDiseaseFamilyMembersRow) GetMembershipBasisOk() (*string, bool)`

GetMembershipBasisOk returns a tuple with the MembershipBasis field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMembershipBasis

`func (o *RareDiseaseFamilyMembersRow) SetMembershipBasis(v string)`

SetMembershipBasis sets MembershipBasis field to given value.

### HasMembershipBasis

`func (o *RareDiseaseFamilyMembersRow) HasMembershipBasis() bool`

HasMembershipBasis returns a boolean if a field has been set.

### SetMembershipBasisNil

`func (o *RareDiseaseFamilyMembersRow) SetMembershipBasisNil(b bool)`

 SetMembershipBasisNil sets the value for MembershipBasis to be an explicit nil

### UnsetMembershipBasis
`func (o *RareDiseaseFamilyMembersRow) UnsetMembershipBasis()`

UnsetMembershipBasis ensures that no value is present for MembershipBasis, not even an explicit nil
### GetIsPrimaryFamily

`func (o *RareDiseaseFamilyMembersRow) GetIsPrimaryFamily() bool`

GetIsPrimaryFamily returns the IsPrimaryFamily field if non-nil, zero value otherwise.

### GetIsPrimaryFamilyOk

`func (o *RareDiseaseFamilyMembersRow) GetIsPrimaryFamilyOk() (*bool, bool)`

GetIsPrimaryFamilyOk returns a tuple with the IsPrimaryFamily field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsPrimaryFamily

`func (o *RareDiseaseFamilyMembersRow) SetIsPrimaryFamily(v bool)`

SetIsPrimaryFamily sets IsPrimaryFamily field to given value.

### HasIsPrimaryFamily

`func (o *RareDiseaseFamilyMembersRow) HasIsPrimaryFamily() bool`

HasIsPrimaryFamily returns a boolean if a field has been set.

### SetIsPrimaryFamilyNil

`func (o *RareDiseaseFamilyMembersRow) SetIsPrimaryFamilyNil(b bool)`

 SetIsPrimaryFamilyNil sets the value for IsPrimaryFamily to be an explicit nil

### UnsetIsPrimaryFamily
`func (o *RareDiseaseFamilyMembersRow) UnsetIsPrimaryFamily()`

UnsetIsPrimaryFamily ensures that no value is present for IsPrimaryFamily, not even an explicit nil
### GetOnsetLabels

`func (o *RareDiseaseFamilyMembersRow) GetOnsetLabels() []string`

GetOnsetLabels returns the OnsetLabels field if non-nil, zero value otherwise.

### GetOnsetLabelsOk

`func (o *RareDiseaseFamilyMembersRow) GetOnsetLabelsOk() (*[]string, bool)`

GetOnsetLabelsOk returns a tuple with the OnsetLabels field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOnsetLabels

`func (o *RareDiseaseFamilyMembersRow) SetOnsetLabels(v []string)`

SetOnsetLabels sets OnsetLabels field to given value.

### HasOnsetLabels

`func (o *RareDiseaseFamilyMembersRow) HasOnsetLabels() bool`

HasOnsetLabels returns a boolean if a field has been set.

### SetOnsetLabelsNil

`func (o *RareDiseaseFamilyMembersRow) SetOnsetLabelsNil(b bool)`

 SetOnsetLabelsNil sets the value for OnsetLabels to be an explicit nil

### UnsetOnsetLabels
`func (o *RareDiseaseFamilyMembersRow) UnsetOnsetLabels()`

UnsetOnsetLabels ensures that no value is present for OnsetLabels, not even an explicit nil
### GetInheritanceLabels

`func (o *RareDiseaseFamilyMembersRow) GetInheritanceLabels() []string`

GetInheritanceLabels returns the InheritanceLabels field if non-nil, zero value otherwise.

### GetInheritanceLabelsOk

`func (o *RareDiseaseFamilyMembersRow) GetInheritanceLabelsOk() (*[]string, bool)`

GetInheritanceLabelsOk returns a tuple with the InheritanceLabels field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInheritanceLabels

`func (o *RareDiseaseFamilyMembersRow) SetInheritanceLabels(v []string)`

SetInheritanceLabels sets InheritanceLabels field to given value.

### HasInheritanceLabels

`func (o *RareDiseaseFamilyMembersRow) HasInheritanceLabels() bool`

HasInheritanceLabels returns a boolean if a field has been set.

### SetInheritanceLabelsNil

`func (o *RareDiseaseFamilyMembersRow) SetInheritanceLabelsNil(b bool)`

 SetInheritanceLabelsNil sets the value for InheritanceLabels to be an explicit nil

### UnsetInheritanceLabels
`func (o *RareDiseaseFamilyMembersRow) UnsetInheritanceLabels()`

UnsetInheritanceLabels ensures that no value is present for InheritanceLabels, not even an explicit nil
### GetClassificationLabel

`func (o *RareDiseaseFamilyMembersRow) GetClassificationLabel() string`

GetClassificationLabel returns the ClassificationLabel field if non-nil, zero value otherwise.

### GetClassificationLabelOk

`func (o *RareDiseaseFamilyMembersRow) GetClassificationLabelOk() (*string, bool)`

GetClassificationLabelOk returns a tuple with the ClassificationLabel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClassificationLabel

`func (o *RareDiseaseFamilyMembersRow) SetClassificationLabel(v string)`

SetClassificationLabel sets ClassificationLabel field to given value.

### HasClassificationLabel

`func (o *RareDiseaseFamilyMembersRow) HasClassificationLabel() bool`

HasClassificationLabel returns a boolean if a field has been set.

### SetClassificationLabelNil

`func (o *RareDiseaseFamilyMembersRow) SetClassificationLabelNil(b bool)`

 SetClassificationLabelNil sets the value for ClassificationLabel to be an explicit nil

### UnsetClassificationLabel
`func (o *RareDiseaseFamilyMembersRow) UnsetClassificationLabel()`

UnsetClassificationLabel ensures that no value is present for ClassificationLabel, not even an explicit nil
### GetClassificationOrphaCode

`func (o *RareDiseaseFamilyMembersRow) GetClassificationOrphaCode() string`

GetClassificationOrphaCode returns the ClassificationOrphaCode field if non-nil, zero value otherwise.

### GetClassificationOrphaCodeOk

`func (o *RareDiseaseFamilyMembersRow) GetClassificationOrphaCodeOk() (*string, bool)`

GetClassificationOrphaCodeOk returns a tuple with the ClassificationOrphaCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClassificationOrphaCode

`func (o *RareDiseaseFamilyMembersRow) SetClassificationOrphaCode(v string)`

SetClassificationOrphaCode sets ClassificationOrphaCode field to given value.

### HasClassificationOrphaCode

`func (o *RareDiseaseFamilyMembersRow) HasClassificationOrphaCode() bool`

HasClassificationOrphaCode returns a boolean if a field has been set.

### SetClassificationOrphaCodeNil

`func (o *RareDiseaseFamilyMembersRow) SetClassificationOrphaCodeNil(b bool)`

 SetClassificationOrphaCodeNil sets the value for ClassificationOrphaCode to be an explicit nil

### UnsetClassificationOrphaCode
`func (o *RareDiseaseFamilyMembersRow) UnsetClassificationOrphaCode()`

UnsetClassificationOrphaCode ensures that no value is present for ClassificationOrphaCode, not even an explicit nil
### GetSourceRelease

`func (o *RareDiseaseFamilyMembersRow) GetSourceRelease() string`

GetSourceRelease returns the SourceRelease field if non-nil, zero value otherwise.

### GetSourceReleaseOk

`func (o *RareDiseaseFamilyMembersRow) GetSourceReleaseOk() (*string, bool)`

GetSourceReleaseOk returns a tuple with the SourceRelease field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceRelease

`func (o *RareDiseaseFamilyMembersRow) SetSourceRelease(v string)`

SetSourceRelease sets SourceRelease field to given value.

### HasSourceRelease

`func (o *RareDiseaseFamilyMembersRow) HasSourceRelease() bool`

HasSourceRelease returns a boolean if a field has been set.

### SetSourceReleaseNil

`func (o *RareDiseaseFamilyMembersRow) SetSourceReleaseNil(b bool)`

 SetSourceReleaseNil sets the value for SourceRelease to be an explicit nil

### UnsetSourceRelease
`func (o *RareDiseaseFamilyMembersRow) UnsetSourceRelease()`

UnsetSourceRelease ensures that no value is present for SourceRelease, not even an explicit nil
### GetSourceUrl

`func (o *RareDiseaseFamilyMembersRow) GetSourceUrl() string`

GetSourceUrl returns the SourceUrl field if non-nil, zero value otherwise.

### GetSourceUrlOk

`func (o *RareDiseaseFamilyMembersRow) GetSourceUrlOk() (*string, bool)`

GetSourceUrlOk returns a tuple with the SourceUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceUrl

`func (o *RareDiseaseFamilyMembersRow) SetSourceUrl(v string)`

SetSourceUrl sets SourceUrl field to given value.

### HasSourceUrl

`func (o *RareDiseaseFamilyMembersRow) HasSourceUrl() bool`

HasSourceUrl returns a boolean if a field has been set.

### SetSourceUrlNil

`func (o *RareDiseaseFamilyMembersRow) SetSourceUrlNil(b bool)`

 SetSourceUrlNil sets the value for SourceUrl to be an explicit nil

### UnsetSourceUrl
`func (o *RareDiseaseFamilyMembersRow) UnsetSourceUrl()`

UnsetSourceUrl ensures that no value is present for SourceUrl, not even an explicit nil
### GetLicenseName

`func (o *RareDiseaseFamilyMembersRow) GetLicenseName() string`

GetLicenseName returns the LicenseName field if non-nil, zero value otherwise.

### GetLicenseNameOk

`func (o *RareDiseaseFamilyMembersRow) GetLicenseNameOk() (*string, bool)`

GetLicenseNameOk returns a tuple with the LicenseName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLicenseName

`func (o *RareDiseaseFamilyMembersRow) SetLicenseName(v string)`

SetLicenseName sets LicenseName field to given value.

### HasLicenseName

`func (o *RareDiseaseFamilyMembersRow) HasLicenseName() bool`

HasLicenseName returns a boolean if a field has been set.

### SetLicenseNameNil

`func (o *RareDiseaseFamilyMembersRow) SetLicenseNameNil(b bool)`

 SetLicenseNameNil sets the value for LicenseName to be an explicit nil

### UnsetLicenseName
`func (o *RareDiseaseFamilyMembersRow) UnsetLicenseName()`

UnsetLicenseName ensures that no value is present for LicenseName, not even an explicit nil
### GetAttribution

`func (o *RareDiseaseFamilyMembersRow) GetAttribution() string`

GetAttribution returns the Attribution field if non-nil, zero value otherwise.

### GetAttributionOk

`func (o *RareDiseaseFamilyMembersRow) GetAttributionOk() (*string, bool)`

GetAttributionOk returns a tuple with the Attribution field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAttribution

`func (o *RareDiseaseFamilyMembersRow) SetAttribution(v string)`

SetAttribution sets Attribution field to given value.

### HasAttribution

`func (o *RareDiseaseFamilyMembersRow) HasAttribution() bool`

HasAttribution returns a boolean if a field has been set.

### SetAttributionNil

`func (o *RareDiseaseFamilyMembersRow) SetAttributionNil(b bool)`

 SetAttributionNil sets the value for Attribution to be an explicit nil

### UnsetAttribution
`func (o *RareDiseaseFamilyMembersRow) UnsetAttribution()`

UnsetAttribution ensures that no value is present for Attribution, not even an explicit nil
### GetTrials

`func (o *RareDiseaseFamilyMembersRow) GetTrials() int64`

GetTrials returns the Trials field if non-nil, zero value otherwise.

### GetTrialsOk

`func (o *RareDiseaseFamilyMembersRow) GetTrialsOk() (*int64, bool)`

GetTrialsOk returns a tuple with the Trials field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTrials

`func (o *RareDiseaseFamilyMembersRow) SetTrials(v int64)`

SetTrials sets Trials field to given value.

### HasTrials

`func (o *RareDiseaseFamilyMembersRow) HasTrials() bool`

HasTrials returns a boolean if a field has been set.

### SetTrialsNil

`func (o *RareDiseaseFamilyMembersRow) SetTrialsNil(b bool)`

 SetTrialsNil sets the value for Trials to be an explicit nil

### UnsetTrials
`func (o *RareDiseaseFamilyMembersRow) UnsetTrials()`

UnsetTrials ensures that no value is present for Trials, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# RareDiseaseFamiliesRow

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**FamilyId** | Pointer to **NullableString** | The family&#39;s MONDO identifier (MONDO:0005298). The key of rare_disease_family_members. | [optional] 
**FamilyName** | Pointer to **NullableString** | The MONDO term&#39;s name as filed, with its own capitalisation and any oddities. | [optional] 
**Slug** | Pointer to **NullableString** | A stable lower-case name for the family, the same rule as the rare disease slug; the MONDO digits are appended when two families would share one. | [optional] 
**MondoDepth** | Pointer to **NullableInt32** | The family term&#39;s shortest distance to a MONDO root, in subClassOf steps. | [optional] 
**MemberCount** | Pointer to **NullableInt32** | How many active rare diseases sit strictly below the family, on either membership basis. | [optional] 
**DiseaseCount** | Pointer to **NullableInt32** | member_count plus the family&#39;s own Orphanet concept or concepts, counted once each. | [optional] 
**DiseaseWithOrganisationCount** | Pointer to **NullableInt32** | Of disease_count, how many rare diseases at least one organisation declares. | [optional] 
**ChildFamilyCount** | Pointer to **NullableInt32** | How many MONDO terms in the graph are a direct child of the family&#39;s term, families or not. | [optional] 
**ParentKind** | Pointer to **NullableString** | What the family&#39;s own term is: rare_disease (an active Orphanet concept), condition (a MeSH condition with no such concept) or mondo_term (neither). | [optional] 
**ParentOrphaCode** | Pointer to **NullableString** | The ORPHA code of the family&#39;s own term when it is an active Orphanet concept; null otherwise. | [optional] 
**ParentConditionUi** | Pointer to **NullableString** | The MeSH condition id the family&#39;s own term cross-references, where one resolves; null otherwise. | [optional] 
**ParentIsListed** | Pointer to **NullableBool** | True when the family&#39;s own term has a page on findsupportfor.com: an active Orphanet concept, or a condition the organisation search has covered. False for a bare MONDO term and for a condition not yet searched. | [optional] 
**OrganisationCount** | Pointer to **NullableInt32** | Distinct patient organisations that declare a disease in the family (or the family&#39;s own condition when it is listed), each counted once however many of the diseases it declares. | [optional] 
**OrganisationServesCount** | Pointer to **NullableInt32** | Of organisation_count, those with at least one declared edge in the family judged as serving people with the disease; the rest are unclear or not yet judged and are still counted in organisation_count. | [optional] 
**FamilyOrganisationCount** | Pointer to **NullableInt32** | Of organisation_count, the organisations that declare the family&#39;s own disease (an Orphanet concept whose MONDO term is the family, or the family&#39;s own condition when it is listed), as against only a disease below it. The rows are on rare_disease_family_organisations. | [optional] 
**SourceRelease** | Pointer to **NullableString** | The MONDO release the family was read from. | [optional] 
**SourceUrl** | Pointer to **NullableString** | The URL of the MONDO source the row was read from. | [optional] 
**LicenseName** | Pointer to **NullableString** | The licence of the MONDO release. | [optional] 
**Attribution** | Pointer to **NullableString** | The attribution line the sources require (the Orphanet alignment and the MONDO release); quote it with any figure taken from the row. | [optional] 

## Methods

### NewRareDiseaseFamiliesRow

`func NewRareDiseaseFamiliesRow() *RareDiseaseFamiliesRow`

NewRareDiseaseFamiliesRow instantiates a new RareDiseaseFamiliesRow object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewRareDiseaseFamiliesRowWithDefaults

`func NewRareDiseaseFamiliesRowWithDefaults() *RareDiseaseFamiliesRow`

NewRareDiseaseFamiliesRowWithDefaults instantiates a new RareDiseaseFamiliesRow object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetFamilyId

`func (o *RareDiseaseFamiliesRow) GetFamilyId() string`

GetFamilyId returns the FamilyId field if non-nil, zero value otherwise.

### GetFamilyIdOk

`func (o *RareDiseaseFamiliesRow) GetFamilyIdOk() (*string, bool)`

GetFamilyIdOk returns a tuple with the FamilyId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFamilyId

`func (o *RareDiseaseFamiliesRow) SetFamilyId(v string)`

SetFamilyId sets FamilyId field to given value.

### HasFamilyId

`func (o *RareDiseaseFamiliesRow) HasFamilyId() bool`

HasFamilyId returns a boolean if a field has been set.

### SetFamilyIdNil

`func (o *RareDiseaseFamiliesRow) SetFamilyIdNil(b bool)`

 SetFamilyIdNil sets the value for FamilyId to be an explicit nil

### UnsetFamilyId
`func (o *RareDiseaseFamiliesRow) UnsetFamilyId()`

UnsetFamilyId ensures that no value is present for FamilyId, not even an explicit nil
### GetFamilyName

`func (o *RareDiseaseFamiliesRow) GetFamilyName() string`

GetFamilyName returns the FamilyName field if non-nil, zero value otherwise.

### GetFamilyNameOk

`func (o *RareDiseaseFamiliesRow) GetFamilyNameOk() (*string, bool)`

GetFamilyNameOk returns a tuple with the FamilyName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFamilyName

`func (o *RareDiseaseFamiliesRow) SetFamilyName(v string)`

SetFamilyName sets FamilyName field to given value.

### HasFamilyName

`func (o *RareDiseaseFamiliesRow) HasFamilyName() bool`

HasFamilyName returns a boolean if a field has been set.

### SetFamilyNameNil

`func (o *RareDiseaseFamiliesRow) SetFamilyNameNil(b bool)`

 SetFamilyNameNil sets the value for FamilyName to be an explicit nil

### UnsetFamilyName
`func (o *RareDiseaseFamiliesRow) UnsetFamilyName()`

UnsetFamilyName ensures that no value is present for FamilyName, not even an explicit nil
### GetSlug

`func (o *RareDiseaseFamiliesRow) GetSlug() string`

GetSlug returns the Slug field if non-nil, zero value otherwise.

### GetSlugOk

`func (o *RareDiseaseFamiliesRow) GetSlugOk() (*string, bool)`

GetSlugOk returns a tuple with the Slug field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSlug

`func (o *RareDiseaseFamiliesRow) SetSlug(v string)`

SetSlug sets Slug field to given value.

### HasSlug

`func (o *RareDiseaseFamiliesRow) HasSlug() bool`

HasSlug returns a boolean if a field has been set.

### SetSlugNil

`func (o *RareDiseaseFamiliesRow) SetSlugNil(b bool)`

 SetSlugNil sets the value for Slug to be an explicit nil

### UnsetSlug
`func (o *RareDiseaseFamiliesRow) UnsetSlug()`

UnsetSlug ensures that no value is present for Slug, not even an explicit nil
### GetMondoDepth

`func (o *RareDiseaseFamiliesRow) GetMondoDepth() int32`

GetMondoDepth returns the MondoDepth field if non-nil, zero value otherwise.

### GetMondoDepthOk

`func (o *RareDiseaseFamiliesRow) GetMondoDepthOk() (*int32, bool)`

GetMondoDepthOk returns a tuple with the MondoDepth field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMondoDepth

`func (o *RareDiseaseFamiliesRow) SetMondoDepth(v int32)`

SetMondoDepth sets MondoDepth field to given value.

### HasMondoDepth

`func (o *RareDiseaseFamiliesRow) HasMondoDepth() bool`

HasMondoDepth returns a boolean if a field has been set.

### SetMondoDepthNil

`func (o *RareDiseaseFamiliesRow) SetMondoDepthNil(b bool)`

 SetMondoDepthNil sets the value for MondoDepth to be an explicit nil

### UnsetMondoDepth
`func (o *RareDiseaseFamiliesRow) UnsetMondoDepth()`

UnsetMondoDepth ensures that no value is present for MondoDepth, not even an explicit nil
### GetMemberCount

`func (o *RareDiseaseFamiliesRow) GetMemberCount() int32`

GetMemberCount returns the MemberCount field if non-nil, zero value otherwise.

### GetMemberCountOk

`func (o *RareDiseaseFamiliesRow) GetMemberCountOk() (*int32, bool)`

GetMemberCountOk returns a tuple with the MemberCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMemberCount

`func (o *RareDiseaseFamiliesRow) SetMemberCount(v int32)`

SetMemberCount sets MemberCount field to given value.

### HasMemberCount

`func (o *RareDiseaseFamiliesRow) HasMemberCount() bool`

HasMemberCount returns a boolean if a field has been set.

### SetMemberCountNil

`func (o *RareDiseaseFamiliesRow) SetMemberCountNil(b bool)`

 SetMemberCountNil sets the value for MemberCount to be an explicit nil

### UnsetMemberCount
`func (o *RareDiseaseFamiliesRow) UnsetMemberCount()`

UnsetMemberCount ensures that no value is present for MemberCount, not even an explicit nil
### GetDiseaseCount

`func (o *RareDiseaseFamiliesRow) GetDiseaseCount() int32`

GetDiseaseCount returns the DiseaseCount field if non-nil, zero value otherwise.

### GetDiseaseCountOk

`func (o *RareDiseaseFamiliesRow) GetDiseaseCountOk() (*int32, bool)`

GetDiseaseCountOk returns a tuple with the DiseaseCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDiseaseCount

`func (o *RareDiseaseFamiliesRow) SetDiseaseCount(v int32)`

SetDiseaseCount sets DiseaseCount field to given value.

### HasDiseaseCount

`func (o *RareDiseaseFamiliesRow) HasDiseaseCount() bool`

HasDiseaseCount returns a boolean if a field has been set.

### SetDiseaseCountNil

`func (o *RareDiseaseFamiliesRow) SetDiseaseCountNil(b bool)`

 SetDiseaseCountNil sets the value for DiseaseCount to be an explicit nil

### UnsetDiseaseCount
`func (o *RareDiseaseFamiliesRow) UnsetDiseaseCount()`

UnsetDiseaseCount ensures that no value is present for DiseaseCount, not even an explicit nil
### GetDiseaseWithOrganisationCount

`func (o *RareDiseaseFamiliesRow) GetDiseaseWithOrganisationCount() int32`

GetDiseaseWithOrganisationCount returns the DiseaseWithOrganisationCount field if non-nil, zero value otherwise.

### GetDiseaseWithOrganisationCountOk

`func (o *RareDiseaseFamiliesRow) GetDiseaseWithOrganisationCountOk() (*int32, bool)`

GetDiseaseWithOrganisationCountOk returns a tuple with the DiseaseWithOrganisationCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDiseaseWithOrganisationCount

`func (o *RareDiseaseFamiliesRow) SetDiseaseWithOrganisationCount(v int32)`

SetDiseaseWithOrganisationCount sets DiseaseWithOrganisationCount field to given value.

### HasDiseaseWithOrganisationCount

`func (o *RareDiseaseFamiliesRow) HasDiseaseWithOrganisationCount() bool`

HasDiseaseWithOrganisationCount returns a boolean if a field has been set.

### SetDiseaseWithOrganisationCountNil

`func (o *RareDiseaseFamiliesRow) SetDiseaseWithOrganisationCountNil(b bool)`

 SetDiseaseWithOrganisationCountNil sets the value for DiseaseWithOrganisationCount to be an explicit nil

### UnsetDiseaseWithOrganisationCount
`func (o *RareDiseaseFamiliesRow) UnsetDiseaseWithOrganisationCount()`

UnsetDiseaseWithOrganisationCount ensures that no value is present for DiseaseWithOrganisationCount, not even an explicit nil
### GetChildFamilyCount

`func (o *RareDiseaseFamiliesRow) GetChildFamilyCount() int32`

GetChildFamilyCount returns the ChildFamilyCount field if non-nil, zero value otherwise.

### GetChildFamilyCountOk

`func (o *RareDiseaseFamiliesRow) GetChildFamilyCountOk() (*int32, bool)`

GetChildFamilyCountOk returns a tuple with the ChildFamilyCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChildFamilyCount

`func (o *RareDiseaseFamiliesRow) SetChildFamilyCount(v int32)`

SetChildFamilyCount sets ChildFamilyCount field to given value.

### HasChildFamilyCount

`func (o *RareDiseaseFamiliesRow) HasChildFamilyCount() bool`

HasChildFamilyCount returns a boolean if a field has been set.

### SetChildFamilyCountNil

`func (o *RareDiseaseFamiliesRow) SetChildFamilyCountNil(b bool)`

 SetChildFamilyCountNil sets the value for ChildFamilyCount to be an explicit nil

### UnsetChildFamilyCount
`func (o *RareDiseaseFamiliesRow) UnsetChildFamilyCount()`

UnsetChildFamilyCount ensures that no value is present for ChildFamilyCount, not even an explicit nil
### GetParentKind

`func (o *RareDiseaseFamiliesRow) GetParentKind() string`

GetParentKind returns the ParentKind field if non-nil, zero value otherwise.

### GetParentKindOk

`func (o *RareDiseaseFamiliesRow) GetParentKindOk() (*string, bool)`

GetParentKindOk returns a tuple with the ParentKind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetParentKind

`func (o *RareDiseaseFamiliesRow) SetParentKind(v string)`

SetParentKind sets ParentKind field to given value.

### HasParentKind

`func (o *RareDiseaseFamiliesRow) HasParentKind() bool`

HasParentKind returns a boolean if a field has been set.

### SetParentKindNil

`func (o *RareDiseaseFamiliesRow) SetParentKindNil(b bool)`

 SetParentKindNil sets the value for ParentKind to be an explicit nil

### UnsetParentKind
`func (o *RareDiseaseFamiliesRow) UnsetParentKind()`

UnsetParentKind ensures that no value is present for ParentKind, not even an explicit nil
### GetParentOrphaCode

`func (o *RareDiseaseFamiliesRow) GetParentOrphaCode() string`

GetParentOrphaCode returns the ParentOrphaCode field if non-nil, zero value otherwise.

### GetParentOrphaCodeOk

`func (o *RareDiseaseFamiliesRow) GetParentOrphaCodeOk() (*string, bool)`

GetParentOrphaCodeOk returns a tuple with the ParentOrphaCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetParentOrphaCode

`func (o *RareDiseaseFamiliesRow) SetParentOrphaCode(v string)`

SetParentOrphaCode sets ParentOrphaCode field to given value.

### HasParentOrphaCode

`func (o *RareDiseaseFamiliesRow) HasParentOrphaCode() bool`

HasParentOrphaCode returns a boolean if a field has been set.

### SetParentOrphaCodeNil

`func (o *RareDiseaseFamiliesRow) SetParentOrphaCodeNil(b bool)`

 SetParentOrphaCodeNil sets the value for ParentOrphaCode to be an explicit nil

### UnsetParentOrphaCode
`func (o *RareDiseaseFamiliesRow) UnsetParentOrphaCode()`

UnsetParentOrphaCode ensures that no value is present for ParentOrphaCode, not even an explicit nil
### GetParentConditionUi

`func (o *RareDiseaseFamiliesRow) GetParentConditionUi() string`

GetParentConditionUi returns the ParentConditionUi field if non-nil, zero value otherwise.

### GetParentConditionUiOk

`func (o *RareDiseaseFamiliesRow) GetParentConditionUiOk() (*string, bool)`

GetParentConditionUiOk returns a tuple with the ParentConditionUi field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetParentConditionUi

`func (o *RareDiseaseFamiliesRow) SetParentConditionUi(v string)`

SetParentConditionUi sets ParentConditionUi field to given value.

### HasParentConditionUi

`func (o *RareDiseaseFamiliesRow) HasParentConditionUi() bool`

HasParentConditionUi returns a boolean if a field has been set.

### SetParentConditionUiNil

`func (o *RareDiseaseFamiliesRow) SetParentConditionUiNil(b bool)`

 SetParentConditionUiNil sets the value for ParentConditionUi to be an explicit nil

### UnsetParentConditionUi
`func (o *RareDiseaseFamiliesRow) UnsetParentConditionUi()`

UnsetParentConditionUi ensures that no value is present for ParentConditionUi, not even an explicit nil
### GetParentIsListed

`func (o *RareDiseaseFamiliesRow) GetParentIsListed() bool`

GetParentIsListed returns the ParentIsListed field if non-nil, zero value otherwise.

### GetParentIsListedOk

`func (o *RareDiseaseFamiliesRow) GetParentIsListedOk() (*bool, bool)`

GetParentIsListedOk returns a tuple with the ParentIsListed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetParentIsListed

`func (o *RareDiseaseFamiliesRow) SetParentIsListed(v bool)`

SetParentIsListed sets ParentIsListed field to given value.

### HasParentIsListed

`func (o *RareDiseaseFamiliesRow) HasParentIsListed() bool`

HasParentIsListed returns a boolean if a field has been set.

### SetParentIsListedNil

`func (o *RareDiseaseFamiliesRow) SetParentIsListedNil(b bool)`

 SetParentIsListedNil sets the value for ParentIsListed to be an explicit nil

### UnsetParentIsListed
`func (o *RareDiseaseFamiliesRow) UnsetParentIsListed()`

UnsetParentIsListed ensures that no value is present for ParentIsListed, not even an explicit nil
### GetOrganisationCount

`func (o *RareDiseaseFamiliesRow) GetOrganisationCount() int32`

GetOrganisationCount returns the OrganisationCount field if non-nil, zero value otherwise.

### GetOrganisationCountOk

`func (o *RareDiseaseFamiliesRow) GetOrganisationCountOk() (*int32, bool)`

GetOrganisationCountOk returns a tuple with the OrganisationCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrganisationCount

`func (o *RareDiseaseFamiliesRow) SetOrganisationCount(v int32)`

SetOrganisationCount sets OrganisationCount field to given value.

### HasOrganisationCount

`func (o *RareDiseaseFamiliesRow) HasOrganisationCount() bool`

HasOrganisationCount returns a boolean if a field has been set.

### SetOrganisationCountNil

`func (o *RareDiseaseFamiliesRow) SetOrganisationCountNil(b bool)`

 SetOrganisationCountNil sets the value for OrganisationCount to be an explicit nil

### UnsetOrganisationCount
`func (o *RareDiseaseFamiliesRow) UnsetOrganisationCount()`

UnsetOrganisationCount ensures that no value is present for OrganisationCount, not even an explicit nil
### GetOrganisationServesCount

`func (o *RareDiseaseFamiliesRow) GetOrganisationServesCount() int32`

GetOrganisationServesCount returns the OrganisationServesCount field if non-nil, zero value otherwise.

### GetOrganisationServesCountOk

`func (o *RareDiseaseFamiliesRow) GetOrganisationServesCountOk() (*int32, bool)`

GetOrganisationServesCountOk returns a tuple with the OrganisationServesCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrganisationServesCount

`func (o *RareDiseaseFamiliesRow) SetOrganisationServesCount(v int32)`

SetOrganisationServesCount sets OrganisationServesCount field to given value.

### HasOrganisationServesCount

`func (o *RareDiseaseFamiliesRow) HasOrganisationServesCount() bool`

HasOrganisationServesCount returns a boolean if a field has been set.

### SetOrganisationServesCountNil

`func (o *RareDiseaseFamiliesRow) SetOrganisationServesCountNil(b bool)`

 SetOrganisationServesCountNil sets the value for OrganisationServesCount to be an explicit nil

### UnsetOrganisationServesCount
`func (o *RareDiseaseFamiliesRow) UnsetOrganisationServesCount()`

UnsetOrganisationServesCount ensures that no value is present for OrganisationServesCount, not even an explicit nil
### GetFamilyOrganisationCount

`func (o *RareDiseaseFamiliesRow) GetFamilyOrganisationCount() int32`

GetFamilyOrganisationCount returns the FamilyOrganisationCount field if non-nil, zero value otherwise.

### GetFamilyOrganisationCountOk

`func (o *RareDiseaseFamiliesRow) GetFamilyOrganisationCountOk() (*int32, bool)`

GetFamilyOrganisationCountOk returns a tuple with the FamilyOrganisationCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFamilyOrganisationCount

`func (o *RareDiseaseFamiliesRow) SetFamilyOrganisationCount(v int32)`

SetFamilyOrganisationCount sets FamilyOrganisationCount field to given value.

### HasFamilyOrganisationCount

`func (o *RareDiseaseFamiliesRow) HasFamilyOrganisationCount() bool`

HasFamilyOrganisationCount returns a boolean if a field has been set.

### SetFamilyOrganisationCountNil

`func (o *RareDiseaseFamiliesRow) SetFamilyOrganisationCountNil(b bool)`

 SetFamilyOrganisationCountNil sets the value for FamilyOrganisationCount to be an explicit nil

### UnsetFamilyOrganisationCount
`func (o *RareDiseaseFamiliesRow) UnsetFamilyOrganisationCount()`

UnsetFamilyOrganisationCount ensures that no value is present for FamilyOrganisationCount, not even an explicit nil
### GetSourceRelease

`func (o *RareDiseaseFamiliesRow) GetSourceRelease() string`

GetSourceRelease returns the SourceRelease field if non-nil, zero value otherwise.

### GetSourceReleaseOk

`func (o *RareDiseaseFamiliesRow) GetSourceReleaseOk() (*string, bool)`

GetSourceReleaseOk returns a tuple with the SourceRelease field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceRelease

`func (o *RareDiseaseFamiliesRow) SetSourceRelease(v string)`

SetSourceRelease sets SourceRelease field to given value.

### HasSourceRelease

`func (o *RareDiseaseFamiliesRow) HasSourceRelease() bool`

HasSourceRelease returns a boolean if a field has been set.

### SetSourceReleaseNil

`func (o *RareDiseaseFamiliesRow) SetSourceReleaseNil(b bool)`

 SetSourceReleaseNil sets the value for SourceRelease to be an explicit nil

### UnsetSourceRelease
`func (o *RareDiseaseFamiliesRow) UnsetSourceRelease()`

UnsetSourceRelease ensures that no value is present for SourceRelease, not even an explicit nil
### GetSourceUrl

`func (o *RareDiseaseFamiliesRow) GetSourceUrl() string`

GetSourceUrl returns the SourceUrl field if non-nil, zero value otherwise.

### GetSourceUrlOk

`func (o *RareDiseaseFamiliesRow) GetSourceUrlOk() (*string, bool)`

GetSourceUrlOk returns a tuple with the SourceUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceUrl

`func (o *RareDiseaseFamiliesRow) SetSourceUrl(v string)`

SetSourceUrl sets SourceUrl field to given value.

### HasSourceUrl

`func (o *RareDiseaseFamiliesRow) HasSourceUrl() bool`

HasSourceUrl returns a boolean if a field has been set.

### SetSourceUrlNil

`func (o *RareDiseaseFamiliesRow) SetSourceUrlNil(b bool)`

 SetSourceUrlNil sets the value for SourceUrl to be an explicit nil

### UnsetSourceUrl
`func (o *RareDiseaseFamiliesRow) UnsetSourceUrl()`

UnsetSourceUrl ensures that no value is present for SourceUrl, not even an explicit nil
### GetLicenseName

`func (o *RareDiseaseFamiliesRow) GetLicenseName() string`

GetLicenseName returns the LicenseName field if non-nil, zero value otherwise.

### GetLicenseNameOk

`func (o *RareDiseaseFamiliesRow) GetLicenseNameOk() (*string, bool)`

GetLicenseNameOk returns a tuple with the LicenseName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLicenseName

`func (o *RareDiseaseFamiliesRow) SetLicenseName(v string)`

SetLicenseName sets LicenseName field to given value.

### HasLicenseName

`func (o *RareDiseaseFamiliesRow) HasLicenseName() bool`

HasLicenseName returns a boolean if a field has been set.

### SetLicenseNameNil

`func (o *RareDiseaseFamiliesRow) SetLicenseNameNil(b bool)`

 SetLicenseNameNil sets the value for LicenseName to be an explicit nil

### UnsetLicenseName
`func (o *RareDiseaseFamiliesRow) UnsetLicenseName()`

UnsetLicenseName ensures that no value is present for LicenseName, not even an explicit nil
### GetAttribution

`func (o *RareDiseaseFamiliesRow) GetAttribution() string`

GetAttribution returns the Attribution field if non-nil, zero value otherwise.

### GetAttributionOk

`func (o *RareDiseaseFamiliesRow) GetAttributionOk() (*string, bool)`

GetAttributionOk returns a tuple with the Attribution field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAttribution

`func (o *RareDiseaseFamiliesRow) SetAttribution(v string)`

SetAttribution sets Attribution field to given value.

### HasAttribution

`func (o *RareDiseaseFamiliesRow) HasAttribution() bool`

HasAttribution returns a boolean if a field has been set.

### SetAttributionNil

`func (o *RareDiseaseFamiliesRow) SetAttributionNil(b bool)`

 SetAttributionNil sets the value for Attribution to be an explicit nil

### UnsetAttribution
`func (o *RareDiseaseFamiliesRow) UnsetAttribution()`

UnsetAttribution ensures that no value is present for Attribution, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



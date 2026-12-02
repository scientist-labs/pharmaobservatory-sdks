# RareDiseaseFamilyOrganisationsRow

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**FamilyOrganisationId** | Pointer to **NullableString** | The identifier of the (family, organisation) pair. | [optional] 
**FamilyId** | Pointer to **NullableString** | The MONDO identifier of the family, the key of rare_disease_families. | [optional] 
**FamilyName** | Pointer to **NullableString** | The family&#39;s name as MONDO files it. | [optional] 
**ParentOrphaCode** | Pointer to **NullableString** | The ORPHA code of the family&#39;s own term when it is an active Orphanet concept; null otherwise. The entry key from rare_diseases. | [optional] 
**PatientOrganisationId** | Pointer to **NullableString** | The organisation&#39;s id, as on the patient_organisation dataset: a spine organisation id when the organisation folded onto one we already hold, else pag:&lt;registrable domain of its website&gt;. | [optional] 
**ServesFamily** | Pointer to **NullableBool** | True when the organisation declares the family&#39;s own disease (an Orphanet concept whose MONDO term is the family, or the family&#39;s own condition when it is listed); false when it declares only diseases below the family. | [optional] 
**FamilyEdgeVerdict** | Pointer to **NullableString** | The verdict over the organisation&#39;s declarations of the family&#39;s own disease: serves, unclear (asked and not callable) or unjudged (not yet asked); null when serves_family is false. | [optional] 
**EdgeVerdict** | Pointer to **NullableString** | The verdict over all the organisation&#39;s declarations in the family: serves when any serves, else unclear when any is unclear, else unjudged. The rows that serve are organisation_serves_count on rare_disease_families. | [optional] 
**ServedOrphaCodes** | Pointer to **[]string** | The ORPHA codes of the diseases of the family the organisation declares (the family&#39;s own concepts and the diseases below it), by disease name then code; empty when its only declaration is the family&#39;s own condition. Parallel to served_disease_names and served_edge_verdicts. | [optional] 
**ServedDiseaseNames** | Pointer to **[]string** | The preferred names of those diseases, in the same order as served_orpha_codes. | [optional] 
**ServedEdgeVerdicts** | Pointer to **[]string** | The verdict of the organisation&#39;s declaration of each of those diseases, in the same order as served_orpha_codes. | [optional] 
**ServedDiseaseCount** | Pointer to **NullableInt32** | How many diseases of the family the organisation declares; the length of served_orpha_codes. | [optional] 
**MemberDiseaseCount** | Pointer to **NullableInt32** | Of served_disease_count, the diseases strictly below the family. | [optional] 
**DeclaredScope** | Pointer to **NullableString** | How much of its work the organisation says the disease is on its representative statement: sole_focus, one_of_several or umbrella; null when it states none. | [optional] 
**DeclaredName** | Pointer to **NullableString** | The disease name the organisation declared on its representative statement. | [optional] 
**SourceUrl** | Pointer to **NullableString** | The page of the organisation&#39;s own website the representative statement came from. | [optional] 
**RetrievedOn** | Pointer to **NullableString** | The date that page was retrieved. | [optional] 
**Credit** | Pointer to **NullableString** | The source credit line for the row: Source: &lt;organisation name&gt;, &lt;page address&gt;, retrieved &lt;date&gt;. Mandatory wherever the row is shown. | [optional] 
**SourceRelease** | Pointer to **NullableString** | The MONDO release the family was read from. | [optional] 
**LicenseName** | Pointer to **NullableString** | The licence of the MONDO release. | [optional] 
**Attribution** | Pointer to **NullableString** | The attribution line the sources require; quote it with any figure taken from the row. | [optional] 

## Methods

### NewRareDiseaseFamilyOrganisationsRow

`func NewRareDiseaseFamilyOrganisationsRow() *RareDiseaseFamilyOrganisationsRow`

NewRareDiseaseFamilyOrganisationsRow instantiates a new RareDiseaseFamilyOrganisationsRow object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewRareDiseaseFamilyOrganisationsRowWithDefaults

`func NewRareDiseaseFamilyOrganisationsRowWithDefaults() *RareDiseaseFamilyOrganisationsRow`

NewRareDiseaseFamilyOrganisationsRowWithDefaults instantiates a new RareDiseaseFamilyOrganisationsRow object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetFamilyOrganisationId

`func (o *RareDiseaseFamilyOrganisationsRow) GetFamilyOrganisationId() string`

GetFamilyOrganisationId returns the FamilyOrganisationId field if non-nil, zero value otherwise.

### GetFamilyOrganisationIdOk

`func (o *RareDiseaseFamilyOrganisationsRow) GetFamilyOrganisationIdOk() (*string, bool)`

GetFamilyOrganisationIdOk returns a tuple with the FamilyOrganisationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFamilyOrganisationId

`func (o *RareDiseaseFamilyOrganisationsRow) SetFamilyOrganisationId(v string)`

SetFamilyOrganisationId sets FamilyOrganisationId field to given value.

### HasFamilyOrganisationId

`func (o *RareDiseaseFamilyOrganisationsRow) HasFamilyOrganisationId() bool`

HasFamilyOrganisationId returns a boolean if a field has been set.

### SetFamilyOrganisationIdNil

`func (o *RareDiseaseFamilyOrganisationsRow) SetFamilyOrganisationIdNil(b bool)`

 SetFamilyOrganisationIdNil sets the value for FamilyOrganisationId to be an explicit nil

### UnsetFamilyOrganisationId
`func (o *RareDiseaseFamilyOrganisationsRow) UnsetFamilyOrganisationId()`

UnsetFamilyOrganisationId ensures that no value is present for FamilyOrganisationId, not even an explicit nil
### GetFamilyId

`func (o *RareDiseaseFamilyOrganisationsRow) GetFamilyId() string`

GetFamilyId returns the FamilyId field if non-nil, zero value otherwise.

### GetFamilyIdOk

`func (o *RareDiseaseFamilyOrganisationsRow) GetFamilyIdOk() (*string, bool)`

GetFamilyIdOk returns a tuple with the FamilyId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFamilyId

`func (o *RareDiseaseFamilyOrganisationsRow) SetFamilyId(v string)`

SetFamilyId sets FamilyId field to given value.

### HasFamilyId

`func (o *RareDiseaseFamilyOrganisationsRow) HasFamilyId() bool`

HasFamilyId returns a boolean if a field has been set.

### SetFamilyIdNil

`func (o *RareDiseaseFamilyOrganisationsRow) SetFamilyIdNil(b bool)`

 SetFamilyIdNil sets the value for FamilyId to be an explicit nil

### UnsetFamilyId
`func (o *RareDiseaseFamilyOrganisationsRow) UnsetFamilyId()`

UnsetFamilyId ensures that no value is present for FamilyId, not even an explicit nil
### GetFamilyName

`func (o *RareDiseaseFamilyOrganisationsRow) GetFamilyName() string`

GetFamilyName returns the FamilyName field if non-nil, zero value otherwise.

### GetFamilyNameOk

`func (o *RareDiseaseFamilyOrganisationsRow) GetFamilyNameOk() (*string, bool)`

GetFamilyNameOk returns a tuple with the FamilyName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFamilyName

`func (o *RareDiseaseFamilyOrganisationsRow) SetFamilyName(v string)`

SetFamilyName sets FamilyName field to given value.

### HasFamilyName

`func (o *RareDiseaseFamilyOrganisationsRow) HasFamilyName() bool`

HasFamilyName returns a boolean if a field has been set.

### SetFamilyNameNil

`func (o *RareDiseaseFamilyOrganisationsRow) SetFamilyNameNil(b bool)`

 SetFamilyNameNil sets the value for FamilyName to be an explicit nil

### UnsetFamilyName
`func (o *RareDiseaseFamilyOrganisationsRow) UnsetFamilyName()`

UnsetFamilyName ensures that no value is present for FamilyName, not even an explicit nil
### GetParentOrphaCode

`func (o *RareDiseaseFamilyOrganisationsRow) GetParentOrphaCode() string`

GetParentOrphaCode returns the ParentOrphaCode field if non-nil, zero value otherwise.

### GetParentOrphaCodeOk

`func (o *RareDiseaseFamilyOrganisationsRow) GetParentOrphaCodeOk() (*string, bool)`

GetParentOrphaCodeOk returns a tuple with the ParentOrphaCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetParentOrphaCode

`func (o *RareDiseaseFamilyOrganisationsRow) SetParentOrphaCode(v string)`

SetParentOrphaCode sets ParentOrphaCode field to given value.

### HasParentOrphaCode

`func (o *RareDiseaseFamilyOrganisationsRow) HasParentOrphaCode() bool`

HasParentOrphaCode returns a boolean if a field has been set.

### SetParentOrphaCodeNil

`func (o *RareDiseaseFamilyOrganisationsRow) SetParentOrphaCodeNil(b bool)`

 SetParentOrphaCodeNil sets the value for ParentOrphaCode to be an explicit nil

### UnsetParentOrphaCode
`func (o *RareDiseaseFamilyOrganisationsRow) UnsetParentOrphaCode()`

UnsetParentOrphaCode ensures that no value is present for ParentOrphaCode, not even an explicit nil
### GetPatientOrganisationId

`func (o *RareDiseaseFamilyOrganisationsRow) GetPatientOrganisationId() string`

GetPatientOrganisationId returns the PatientOrganisationId field if non-nil, zero value otherwise.

### GetPatientOrganisationIdOk

`func (o *RareDiseaseFamilyOrganisationsRow) GetPatientOrganisationIdOk() (*string, bool)`

GetPatientOrganisationIdOk returns a tuple with the PatientOrganisationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPatientOrganisationId

`func (o *RareDiseaseFamilyOrganisationsRow) SetPatientOrganisationId(v string)`

SetPatientOrganisationId sets PatientOrganisationId field to given value.

### HasPatientOrganisationId

`func (o *RareDiseaseFamilyOrganisationsRow) HasPatientOrganisationId() bool`

HasPatientOrganisationId returns a boolean if a field has been set.

### SetPatientOrganisationIdNil

`func (o *RareDiseaseFamilyOrganisationsRow) SetPatientOrganisationIdNil(b bool)`

 SetPatientOrganisationIdNil sets the value for PatientOrganisationId to be an explicit nil

### UnsetPatientOrganisationId
`func (o *RareDiseaseFamilyOrganisationsRow) UnsetPatientOrganisationId()`

UnsetPatientOrganisationId ensures that no value is present for PatientOrganisationId, not even an explicit nil
### GetServesFamily

`func (o *RareDiseaseFamilyOrganisationsRow) GetServesFamily() bool`

GetServesFamily returns the ServesFamily field if non-nil, zero value otherwise.

### GetServesFamilyOk

`func (o *RareDiseaseFamilyOrganisationsRow) GetServesFamilyOk() (*bool, bool)`

GetServesFamilyOk returns a tuple with the ServesFamily field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServesFamily

`func (o *RareDiseaseFamilyOrganisationsRow) SetServesFamily(v bool)`

SetServesFamily sets ServesFamily field to given value.

### HasServesFamily

`func (o *RareDiseaseFamilyOrganisationsRow) HasServesFamily() bool`

HasServesFamily returns a boolean if a field has been set.

### SetServesFamilyNil

`func (o *RareDiseaseFamilyOrganisationsRow) SetServesFamilyNil(b bool)`

 SetServesFamilyNil sets the value for ServesFamily to be an explicit nil

### UnsetServesFamily
`func (o *RareDiseaseFamilyOrganisationsRow) UnsetServesFamily()`

UnsetServesFamily ensures that no value is present for ServesFamily, not even an explicit nil
### GetFamilyEdgeVerdict

`func (o *RareDiseaseFamilyOrganisationsRow) GetFamilyEdgeVerdict() string`

GetFamilyEdgeVerdict returns the FamilyEdgeVerdict field if non-nil, zero value otherwise.

### GetFamilyEdgeVerdictOk

`func (o *RareDiseaseFamilyOrganisationsRow) GetFamilyEdgeVerdictOk() (*string, bool)`

GetFamilyEdgeVerdictOk returns a tuple with the FamilyEdgeVerdict field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFamilyEdgeVerdict

`func (o *RareDiseaseFamilyOrganisationsRow) SetFamilyEdgeVerdict(v string)`

SetFamilyEdgeVerdict sets FamilyEdgeVerdict field to given value.

### HasFamilyEdgeVerdict

`func (o *RareDiseaseFamilyOrganisationsRow) HasFamilyEdgeVerdict() bool`

HasFamilyEdgeVerdict returns a boolean if a field has been set.

### SetFamilyEdgeVerdictNil

`func (o *RareDiseaseFamilyOrganisationsRow) SetFamilyEdgeVerdictNil(b bool)`

 SetFamilyEdgeVerdictNil sets the value for FamilyEdgeVerdict to be an explicit nil

### UnsetFamilyEdgeVerdict
`func (o *RareDiseaseFamilyOrganisationsRow) UnsetFamilyEdgeVerdict()`

UnsetFamilyEdgeVerdict ensures that no value is present for FamilyEdgeVerdict, not even an explicit nil
### GetEdgeVerdict

`func (o *RareDiseaseFamilyOrganisationsRow) GetEdgeVerdict() string`

GetEdgeVerdict returns the EdgeVerdict field if non-nil, zero value otherwise.

### GetEdgeVerdictOk

`func (o *RareDiseaseFamilyOrganisationsRow) GetEdgeVerdictOk() (*string, bool)`

GetEdgeVerdictOk returns a tuple with the EdgeVerdict field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEdgeVerdict

`func (o *RareDiseaseFamilyOrganisationsRow) SetEdgeVerdict(v string)`

SetEdgeVerdict sets EdgeVerdict field to given value.

### HasEdgeVerdict

`func (o *RareDiseaseFamilyOrganisationsRow) HasEdgeVerdict() bool`

HasEdgeVerdict returns a boolean if a field has been set.

### SetEdgeVerdictNil

`func (o *RareDiseaseFamilyOrganisationsRow) SetEdgeVerdictNil(b bool)`

 SetEdgeVerdictNil sets the value for EdgeVerdict to be an explicit nil

### UnsetEdgeVerdict
`func (o *RareDiseaseFamilyOrganisationsRow) UnsetEdgeVerdict()`

UnsetEdgeVerdict ensures that no value is present for EdgeVerdict, not even an explicit nil
### GetServedOrphaCodes

`func (o *RareDiseaseFamilyOrganisationsRow) GetServedOrphaCodes() []string`

GetServedOrphaCodes returns the ServedOrphaCodes field if non-nil, zero value otherwise.

### GetServedOrphaCodesOk

`func (o *RareDiseaseFamilyOrganisationsRow) GetServedOrphaCodesOk() (*[]string, bool)`

GetServedOrphaCodesOk returns a tuple with the ServedOrphaCodes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServedOrphaCodes

`func (o *RareDiseaseFamilyOrganisationsRow) SetServedOrphaCodes(v []string)`

SetServedOrphaCodes sets ServedOrphaCodes field to given value.

### HasServedOrphaCodes

`func (o *RareDiseaseFamilyOrganisationsRow) HasServedOrphaCodes() bool`

HasServedOrphaCodes returns a boolean if a field has been set.

### SetServedOrphaCodesNil

`func (o *RareDiseaseFamilyOrganisationsRow) SetServedOrphaCodesNil(b bool)`

 SetServedOrphaCodesNil sets the value for ServedOrphaCodes to be an explicit nil

### UnsetServedOrphaCodes
`func (o *RareDiseaseFamilyOrganisationsRow) UnsetServedOrphaCodes()`

UnsetServedOrphaCodes ensures that no value is present for ServedOrphaCodes, not even an explicit nil
### GetServedDiseaseNames

`func (o *RareDiseaseFamilyOrganisationsRow) GetServedDiseaseNames() []string`

GetServedDiseaseNames returns the ServedDiseaseNames field if non-nil, zero value otherwise.

### GetServedDiseaseNamesOk

`func (o *RareDiseaseFamilyOrganisationsRow) GetServedDiseaseNamesOk() (*[]string, bool)`

GetServedDiseaseNamesOk returns a tuple with the ServedDiseaseNames field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServedDiseaseNames

`func (o *RareDiseaseFamilyOrganisationsRow) SetServedDiseaseNames(v []string)`

SetServedDiseaseNames sets ServedDiseaseNames field to given value.

### HasServedDiseaseNames

`func (o *RareDiseaseFamilyOrganisationsRow) HasServedDiseaseNames() bool`

HasServedDiseaseNames returns a boolean if a field has been set.

### SetServedDiseaseNamesNil

`func (o *RareDiseaseFamilyOrganisationsRow) SetServedDiseaseNamesNil(b bool)`

 SetServedDiseaseNamesNil sets the value for ServedDiseaseNames to be an explicit nil

### UnsetServedDiseaseNames
`func (o *RareDiseaseFamilyOrganisationsRow) UnsetServedDiseaseNames()`

UnsetServedDiseaseNames ensures that no value is present for ServedDiseaseNames, not even an explicit nil
### GetServedEdgeVerdicts

`func (o *RareDiseaseFamilyOrganisationsRow) GetServedEdgeVerdicts() []string`

GetServedEdgeVerdicts returns the ServedEdgeVerdicts field if non-nil, zero value otherwise.

### GetServedEdgeVerdictsOk

`func (o *RareDiseaseFamilyOrganisationsRow) GetServedEdgeVerdictsOk() (*[]string, bool)`

GetServedEdgeVerdictsOk returns a tuple with the ServedEdgeVerdicts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServedEdgeVerdicts

`func (o *RareDiseaseFamilyOrganisationsRow) SetServedEdgeVerdicts(v []string)`

SetServedEdgeVerdicts sets ServedEdgeVerdicts field to given value.

### HasServedEdgeVerdicts

`func (o *RareDiseaseFamilyOrganisationsRow) HasServedEdgeVerdicts() bool`

HasServedEdgeVerdicts returns a boolean if a field has been set.

### SetServedEdgeVerdictsNil

`func (o *RareDiseaseFamilyOrganisationsRow) SetServedEdgeVerdictsNil(b bool)`

 SetServedEdgeVerdictsNil sets the value for ServedEdgeVerdicts to be an explicit nil

### UnsetServedEdgeVerdicts
`func (o *RareDiseaseFamilyOrganisationsRow) UnsetServedEdgeVerdicts()`

UnsetServedEdgeVerdicts ensures that no value is present for ServedEdgeVerdicts, not even an explicit nil
### GetServedDiseaseCount

`func (o *RareDiseaseFamilyOrganisationsRow) GetServedDiseaseCount() int32`

GetServedDiseaseCount returns the ServedDiseaseCount field if non-nil, zero value otherwise.

### GetServedDiseaseCountOk

`func (o *RareDiseaseFamilyOrganisationsRow) GetServedDiseaseCountOk() (*int32, bool)`

GetServedDiseaseCountOk returns a tuple with the ServedDiseaseCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServedDiseaseCount

`func (o *RareDiseaseFamilyOrganisationsRow) SetServedDiseaseCount(v int32)`

SetServedDiseaseCount sets ServedDiseaseCount field to given value.

### HasServedDiseaseCount

`func (o *RareDiseaseFamilyOrganisationsRow) HasServedDiseaseCount() bool`

HasServedDiseaseCount returns a boolean if a field has been set.

### SetServedDiseaseCountNil

`func (o *RareDiseaseFamilyOrganisationsRow) SetServedDiseaseCountNil(b bool)`

 SetServedDiseaseCountNil sets the value for ServedDiseaseCount to be an explicit nil

### UnsetServedDiseaseCount
`func (o *RareDiseaseFamilyOrganisationsRow) UnsetServedDiseaseCount()`

UnsetServedDiseaseCount ensures that no value is present for ServedDiseaseCount, not even an explicit nil
### GetMemberDiseaseCount

`func (o *RareDiseaseFamilyOrganisationsRow) GetMemberDiseaseCount() int32`

GetMemberDiseaseCount returns the MemberDiseaseCount field if non-nil, zero value otherwise.

### GetMemberDiseaseCountOk

`func (o *RareDiseaseFamilyOrganisationsRow) GetMemberDiseaseCountOk() (*int32, bool)`

GetMemberDiseaseCountOk returns a tuple with the MemberDiseaseCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMemberDiseaseCount

`func (o *RareDiseaseFamilyOrganisationsRow) SetMemberDiseaseCount(v int32)`

SetMemberDiseaseCount sets MemberDiseaseCount field to given value.

### HasMemberDiseaseCount

`func (o *RareDiseaseFamilyOrganisationsRow) HasMemberDiseaseCount() bool`

HasMemberDiseaseCount returns a boolean if a field has been set.

### SetMemberDiseaseCountNil

`func (o *RareDiseaseFamilyOrganisationsRow) SetMemberDiseaseCountNil(b bool)`

 SetMemberDiseaseCountNil sets the value for MemberDiseaseCount to be an explicit nil

### UnsetMemberDiseaseCount
`func (o *RareDiseaseFamilyOrganisationsRow) UnsetMemberDiseaseCount()`

UnsetMemberDiseaseCount ensures that no value is present for MemberDiseaseCount, not even an explicit nil
### GetDeclaredScope

`func (o *RareDiseaseFamilyOrganisationsRow) GetDeclaredScope() string`

GetDeclaredScope returns the DeclaredScope field if non-nil, zero value otherwise.

### GetDeclaredScopeOk

`func (o *RareDiseaseFamilyOrganisationsRow) GetDeclaredScopeOk() (*string, bool)`

GetDeclaredScopeOk returns a tuple with the DeclaredScope field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeclaredScope

`func (o *RareDiseaseFamilyOrganisationsRow) SetDeclaredScope(v string)`

SetDeclaredScope sets DeclaredScope field to given value.

### HasDeclaredScope

`func (o *RareDiseaseFamilyOrganisationsRow) HasDeclaredScope() bool`

HasDeclaredScope returns a boolean if a field has been set.

### SetDeclaredScopeNil

`func (o *RareDiseaseFamilyOrganisationsRow) SetDeclaredScopeNil(b bool)`

 SetDeclaredScopeNil sets the value for DeclaredScope to be an explicit nil

### UnsetDeclaredScope
`func (o *RareDiseaseFamilyOrganisationsRow) UnsetDeclaredScope()`

UnsetDeclaredScope ensures that no value is present for DeclaredScope, not even an explicit nil
### GetDeclaredName

`func (o *RareDiseaseFamilyOrganisationsRow) GetDeclaredName() string`

GetDeclaredName returns the DeclaredName field if non-nil, zero value otherwise.

### GetDeclaredNameOk

`func (o *RareDiseaseFamilyOrganisationsRow) GetDeclaredNameOk() (*string, bool)`

GetDeclaredNameOk returns a tuple with the DeclaredName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeclaredName

`func (o *RareDiseaseFamilyOrganisationsRow) SetDeclaredName(v string)`

SetDeclaredName sets DeclaredName field to given value.

### HasDeclaredName

`func (o *RareDiseaseFamilyOrganisationsRow) HasDeclaredName() bool`

HasDeclaredName returns a boolean if a field has been set.

### SetDeclaredNameNil

`func (o *RareDiseaseFamilyOrganisationsRow) SetDeclaredNameNil(b bool)`

 SetDeclaredNameNil sets the value for DeclaredName to be an explicit nil

### UnsetDeclaredName
`func (o *RareDiseaseFamilyOrganisationsRow) UnsetDeclaredName()`

UnsetDeclaredName ensures that no value is present for DeclaredName, not even an explicit nil
### GetSourceUrl

`func (o *RareDiseaseFamilyOrganisationsRow) GetSourceUrl() string`

GetSourceUrl returns the SourceUrl field if non-nil, zero value otherwise.

### GetSourceUrlOk

`func (o *RareDiseaseFamilyOrganisationsRow) GetSourceUrlOk() (*string, bool)`

GetSourceUrlOk returns a tuple with the SourceUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceUrl

`func (o *RareDiseaseFamilyOrganisationsRow) SetSourceUrl(v string)`

SetSourceUrl sets SourceUrl field to given value.

### HasSourceUrl

`func (o *RareDiseaseFamilyOrganisationsRow) HasSourceUrl() bool`

HasSourceUrl returns a boolean if a field has been set.

### SetSourceUrlNil

`func (o *RareDiseaseFamilyOrganisationsRow) SetSourceUrlNil(b bool)`

 SetSourceUrlNil sets the value for SourceUrl to be an explicit nil

### UnsetSourceUrl
`func (o *RareDiseaseFamilyOrganisationsRow) UnsetSourceUrl()`

UnsetSourceUrl ensures that no value is present for SourceUrl, not even an explicit nil
### GetRetrievedOn

`func (o *RareDiseaseFamilyOrganisationsRow) GetRetrievedOn() string`

GetRetrievedOn returns the RetrievedOn field if non-nil, zero value otherwise.

### GetRetrievedOnOk

`func (o *RareDiseaseFamilyOrganisationsRow) GetRetrievedOnOk() (*string, bool)`

GetRetrievedOnOk returns a tuple with the RetrievedOn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRetrievedOn

`func (o *RareDiseaseFamilyOrganisationsRow) SetRetrievedOn(v string)`

SetRetrievedOn sets RetrievedOn field to given value.

### HasRetrievedOn

`func (o *RareDiseaseFamilyOrganisationsRow) HasRetrievedOn() bool`

HasRetrievedOn returns a boolean if a field has been set.

### SetRetrievedOnNil

`func (o *RareDiseaseFamilyOrganisationsRow) SetRetrievedOnNil(b bool)`

 SetRetrievedOnNil sets the value for RetrievedOn to be an explicit nil

### UnsetRetrievedOn
`func (o *RareDiseaseFamilyOrganisationsRow) UnsetRetrievedOn()`

UnsetRetrievedOn ensures that no value is present for RetrievedOn, not even an explicit nil
### GetCredit

`func (o *RareDiseaseFamilyOrganisationsRow) GetCredit() string`

GetCredit returns the Credit field if non-nil, zero value otherwise.

### GetCreditOk

`func (o *RareDiseaseFamilyOrganisationsRow) GetCreditOk() (*string, bool)`

GetCreditOk returns a tuple with the Credit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCredit

`func (o *RareDiseaseFamilyOrganisationsRow) SetCredit(v string)`

SetCredit sets Credit field to given value.

### HasCredit

`func (o *RareDiseaseFamilyOrganisationsRow) HasCredit() bool`

HasCredit returns a boolean if a field has been set.

### SetCreditNil

`func (o *RareDiseaseFamilyOrganisationsRow) SetCreditNil(b bool)`

 SetCreditNil sets the value for Credit to be an explicit nil

### UnsetCredit
`func (o *RareDiseaseFamilyOrganisationsRow) UnsetCredit()`

UnsetCredit ensures that no value is present for Credit, not even an explicit nil
### GetSourceRelease

`func (o *RareDiseaseFamilyOrganisationsRow) GetSourceRelease() string`

GetSourceRelease returns the SourceRelease field if non-nil, zero value otherwise.

### GetSourceReleaseOk

`func (o *RareDiseaseFamilyOrganisationsRow) GetSourceReleaseOk() (*string, bool)`

GetSourceReleaseOk returns a tuple with the SourceRelease field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceRelease

`func (o *RareDiseaseFamilyOrganisationsRow) SetSourceRelease(v string)`

SetSourceRelease sets SourceRelease field to given value.

### HasSourceRelease

`func (o *RareDiseaseFamilyOrganisationsRow) HasSourceRelease() bool`

HasSourceRelease returns a boolean if a field has been set.

### SetSourceReleaseNil

`func (o *RareDiseaseFamilyOrganisationsRow) SetSourceReleaseNil(b bool)`

 SetSourceReleaseNil sets the value for SourceRelease to be an explicit nil

### UnsetSourceRelease
`func (o *RareDiseaseFamilyOrganisationsRow) UnsetSourceRelease()`

UnsetSourceRelease ensures that no value is present for SourceRelease, not even an explicit nil
### GetLicenseName

`func (o *RareDiseaseFamilyOrganisationsRow) GetLicenseName() string`

GetLicenseName returns the LicenseName field if non-nil, zero value otherwise.

### GetLicenseNameOk

`func (o *RareDiseaseFamilyOrganisationsRow) GetLicenseNameOk() (*string, bool)`

GetLicenseNameOk returns a tuple with the LicenseName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLicenseName

`func (o *RareDiseaseFamilyOrganisationsRow) SetLicenseName(v string)`

SetLicenseName sets LicenseName field to given value.

### HasLicenseName

`func (o *RareDiseaseFamilyOrganisationsRow) HasLicenseName() bool`

HasLicenseName returns a boolean if a field has been set.

### SetLicenseNameNil

`func (o *RareDiseaseFamilyOrganisationsRow) SetLicenseNameNil(b bool)`

 SetLicenseNameNil sets the value for LicenseName to be an explicit nil

### UnsetLicenseName
`func (o *RareDiseaseFamilyOrganisationsRow) UnsetLicenseName()`

UnsetLicenseName ensures that no value is present for LicenseName, not even an explicit nil
### GetAttribution

`func (o *RareDiseaseFamilyOrganisationsRow) GetAttribution() string`

GetAttribution returns the Attribution field if non-nil, zero value otherwise.

### GetAttributionOk

`func (o *RareDiseaseFamilyOrganisationsRow) GetAttributionOk() (*string, bool)`

GetAttributionOk returns a tuple with the Attribution field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAttribution

`func (o *RareDiseaseFamilyOrganisationsRow) SetAttribution(v string)`

SetAttribution sets Attribution field to given value.

### HasAttribution

`func (o *RareDiseaseFamilyOrganisationsRow) HasAttribution() bool`

HasAttribution returns a boolean if a field has been set.

### SetAttributionNil

`func (o *RareDiseaseFamilyOrganisationsRow) SetAttributionNil(b bool)`

 SetAttributionNil sets the value for Attribution to be an explicit nil

### UnsetAttribution
`func (o *RareDiseaseFamilyOrganisationsRow) UnsetAttribution()`

UnsetAttribution ensures that no value is present for Attribution, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



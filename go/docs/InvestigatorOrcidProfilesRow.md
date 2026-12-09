# InvestigatorOrcidProfilesRow

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**InvestigatorPersonId** | Pointer to **NullableString** | The investigator&#39;s resolved person key, the id in the web page address (/people/&lt;id&gt;). The entry key of the investigators object type. | [optional] 
**Orcid** | Pointer to **NullableString** | The bare ORCID iD (0000-0000-0000-000X). | [optional] 
**OrcidUrl** | Pointer to **NullableString** | The public ORCID record, https://orcid.org/&lt;iD&gt;. | [optional] 
**Keywords** | Pointer to **[]string** | The keywords the researcher made public on ORCID, sorted; empty when there are none. | [optional] 
**ResearcherUrls** | Pointer to **[]string** | The researcher URLs made public on ORCID, http and https only, sorted; empty when there are none. | [optional] 
**NKeywords** | Pointer to **NullableInt32** | The number of keywords. | [optional] 
**NResearcherUrls** | Pointer to **NullableInt32** | The number of researcher URLs. | [optional] 

## Methods

### NewInvestigatorOrcidProfilesRow

`func NewInvestigatorOrcidProfilesRow() *InvestigatorOrcidProfilesRow`

NewInvestigatorOrcidProfilesRow instantiates a new InvestigatorOrcidProfilesRow object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInvestigatorOrcidProfilesRowWithDefaults

`func NewInvestigatorOrcidProfilesRowWithDefaults() *InvestigatorOrcidProfilesRow`

NewInvestigatorOrcidProfilesRowWithDefaults instantiates a new InvestigatorOrcidProfilesRow object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetInvestigatorPersonId

`func (o *InvestigatorOrcidProfilesRow) GetInvestigatorPersonId() string`

GetInvestigatorPersonId returns the InvestigatorPersonId field if non-nil, zero value otherwise.

### GetInvestigatorPersonIdOk

`func (o *InvestigatorOrcidProfilesRow) GetInvestigatorPersonIdOk() (*string, bool)`

GetInvestigatorPersonIdOk returns a tuple with the InvestigatorPersonId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInvestigatorPersonId

`func (o *InvestigatorOrcidProfilesRow) SetInvestigatorPersonId(v string)`

SetInvestigatorPersonId sets InvestigatorPersonId field to given value.

### HasInvestigatorPersonId

`func (o *InvestigatorOrcidProfilesRow) HasInvestigatorPersonId() bool`

HasInvestigatorPersonId returns a boolean if a field has been set.

### SetInvestigatorPersonIdNil

`func (o *InvestigatorOrcidProfilesRow) SetInvestigatorPersonIdNil(b bool)`

 SetInvestigatorPersonIdNil sets the value for InvestigatorPersonId to be an explicit nil

### UnsetInvestigatorPersonId
`func (o *InvestigatorOrcidProfilesRow) UnsetInvestigatorPersonId()`

UnsetInvestigatorPersonId ensures that no value is present for InvestigatorPersonId, not even an explicit nil
### GetOrcid

`func (o *InvestigatorOrcidProfilesRow) GetOrcid() string`

GetOrcid returns the Orcid field if non-nil, zero value otherwise.

### GetOrcidOk

`func (o *InvestigatorOrcidProfilesRow) GetOrcidOk() (*string, bool)`

GetOrcidOk returns a tuple with the Orcid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrcid

`func (o *InvestigatorOrcidProfilesRow) SetOrcid(v string)`

SetOrcid sets Orcid field to given value.

### HasOrcid

`func (o *InvestigatorOrcidProfilesRow) HasOrcid() bool`

HasOrcid returns a boolean if a field has been set.

### SetOrcidNil

`func (o *InvestigatorOrcidProfilesRow) SetOrcidNil(b bool)`

 SetOrcidNil sets the value for Orcid to be an explicit nil

### UnsetOrcid
`func (o *InvestigatorOrcidProfilesRow) UnsetOrcid()`

UnsetOrcid ensures that no value is present for Orcid, not even an explicit nil
### GetOrcidUrl

`func (o *InvestigatorOrcidProfilesRow) GetOrcidUrl() string`

GetOrcidUrl returns the OrcidUrl field if non-nil, zero value otherwise.

### GetOrcidUrlOk

`func (o *InvestigatorOrcidProfilesRow) GetOrcidUrlOk() (*string, bool)`

GetOrcidUrlOk returns a tuple with the OrcidUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrcidUrl

`func (o *InvestigatorOrcidProfilesRow) SetOrcidUrl(v string)`

SetOrcidUrl sets OrcidUrl field to given value.

### HasOrcidUrl

`func (o *InvestigatorOrcidProfilesRow) HasOrcidUrl() bool`

HasOrcidUrl returns a boolean if a field has been set.

### SetOrcidUrlNil

`func (o *InvestigatorOrcidProfilesRow) SetOrcidUrlNil(b bool)`

 SetOrcidUrlNil sets the value for OrcidUrl to be an explicit nil

### UnsetOrcidUrl
`func (o *InvestigatorOrcidProfilesRow) UnsetOrcidUrl()`

UnsetOrcidUrl ensures that no value is present for OrcidUrl, not even an explicit nil
### GetKeywords

`func (o *InvestigatorOrcidProfilesRow) GetKeywords() []string`

GetKeywords returns the Keywords field if non-nil, zero value otherwise.

### GetKeywordsOk

`func (o *InvestigatorOrcidProfilesRow) GetKeywordsOk() (*[]string, bool)`

GetKeywordsOk returns a tuple with the Keywords field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKeywords

`func (o *InvestigatorOrcidProfilesRow) SetKeywords(v []string)`

SetKeywords sets Keywords field to given value.

### HasKeywords

`func (o *InvestigatorOrcidProfilesRow) HasKeywords() bool`

HasKeywords returns a boolean if a field has been set.

### SetKeywordsNil

`func (o *InvestigatorOrcidProfilesRow) SetKeywordsNil(b bool)`

 SetKeywordsNil sets the value for Keywords to be an explicit nil

### UnsetKeywords
`func (o *InvestigatorOrcidProfilesRow) UnsetKeywords()`

UnsetKeywords ensures that no value is present for Keywords, not even an explicit nil
### GetResearcherUrls

`func (o *InvestigatorOrcidProfilesRow) GetResearcherUrls() []string`

GetResearcherUrls returns the ResearcherUrls field if non-nil, zero value otherwise.

### GetResearcherUrlsOk

`func (o *InvestigatorOrcidProfilesRow) GetResearcherUrlsOk() (*[]string, bool)`

GetResearcherUrlsOk returns a tuple with the ResearcherUrls field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResearcherUrls

`func (o *InvestigatorOrcidProfilesRow) SetResearcherUrls(v []string)`

SetResearcherUrls sets ResearcherUrls field to given value.

### HasResearcherUrls

`func (o *InvestigatorOrcidProfilesRow) HasResearcherUrls() bool`

HasResearcherUrls returns a boolean if a field has been set.

### SetResearcherUrlsNil

`func (o *InvestigatorOrcidProfilesRow) SetResearcherUrlsNil(b bool)`

 SetResearcherUrlsNil sets the value for ResearcherUrls to be an explicit nil

### UnsetResearcherUrls
`func (o *InvestigatorOrcidProfilesRow) UnsetResearcherUrls()`

UnsetResearcherUrls ensures that no value is present for ResearcherUrls, not even an explicit nil
### GetNKeywords

`func (o *InvestigatorOrcidProfilesRow) GetNKeywords() int32`

GetNKeywords returns the NKeywords field if non-nil, zero value otherwise.

### GetNKeywordsOk

`func (o *InvestigatorOrcidProfilesRow) GetNKeywordsOk() (*int32, bool)`

GetNKeywordsOk returns a tuple with the NKeywords field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNKeywords

`func (o *InvestigatorOrcidProfilesRow) SetNKeywords(v int32)`

SetNKeywords sets NKeywords field to given value.

### HasNKeywords

`func (o *InvestigatorOrcidProfilesRow) HasNKeywords() bool`

HasNKeywords returns a boolean if a field has been set.

### SetNKeywordsNil

`func (o *InvestigatorOrcidProfilesRow) SetNKeywordsNil(b bool)`

 SetNKeywordsNil sets the value for NKeywords to be an explicit nil

### UnsetNKeywords
`func (o *InvestigatorOrcidProfilesRow) UnsetNKeywords()`

UnsetNKeywords ensures that no value is present for NKeywords, not even an explicit nil
### GetNResearcherUrls

`func (o *InvestigatorOrcidProfilesRow) GetNResearcherUrls() int32`

GetNResearcherUrls returns the NResearcherUrls field if non-nil, zero value otherwise.

### GetNResearcherUrlsOk

`func (o *InvestigatorOrcidProfilesRow) GetNResearcherUrlsOk() (*int32, bool)`

GetNResearcherUrlsOk returns a tuple with the NResearcherUrls field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNResearcherUrls

`func (o *InvestigatorOrcidProfilesRow) SetNResearcherUrls(v int32)`

SetNResearcherUrls sets NResearcherUrls field to given value.

### HasNResearcherUrls

`func (o *InvestigatorOrcidProfilesRow) HasNResearcherUrls() bool`

HasNResearcherUrls returns a boolean if a field has been set.

### SetNResearcherUrlsNil

`func (o *InvestigatorOrcidProfilesRow) SetNResearcherUrlsNil(b bool)`

 SetNResearcherUrlsNil sets the value for NResearcherUrls to be an explicit nil

### UnsetNResearcherUrls
`func (o *InvestigatorOrcidProfilesRow) UnsetNResearcherUrls()`

UnsetNResearcherUrls ensures that no value is present for NResearcherUrls, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



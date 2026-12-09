# PersonAuthorIdsRow

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**InvestigatorPersonId** | Pointer to **NullableString** | The investigator&#39;s resolved person key, the id in the web page address (/people/&lt;id&gt;). The entry key of the investigators object type. | [optional] 
**Aid** | Pointer to **NullableInt32** | The PKG author id, never 0. | [optional] 
**NLinkedBylines** | Pointer to **NullableInt32** | How many of the person&#39;s already-linked bylines carry this author id. | [optional] 
**LinkBases** | Pointer to **NullableString** | How the person was linked to those bylines, comma-joined: ledger, orcid, trial_corroborated. | [optional] 
**HIndex** | Pointer to **NullableInt32** | PKG&#39;s h-index for the author id over all of PubMed. | [optional] 
**PaperNum** | Pointer to **NullableInt32** | PKG&#39;s count of papers under the author id over all of PubMed. | [optional] 
**BeginYear** | Pointer to **NullableInt32** | The first publication year PKG records for the author id. | [optional] 
**RecentYear** | Pointer to **NullableInt32** | The most recent publication year PKG records for the author id. | [optional] 
**NHeldPapersSameAid** | Pointer to **NullableInt32** | Held papers PKG puts under this author id. | [optional] 
**NHeldPapersNotLinked** | Pointer to **NullableInt32** | Of n_held_papers_same_aid, the papers that are not among this person&#39;s linked papers. | [optional] 
**ReleaseId** | Pointer to **NullableString** | The PubMed Knowledge Graph release the id came from. | [optional] 

## Methods

### NewPersonAuthorIdsRow

`func NewPersonAuthorIdsRow() *PersonAuthorIdsRow`

NewPersonAuthorIdsRow instantiates a new PersonAuthorIdsRow object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPersonAuthorIdsRowWithDefaults

`func NewPersonAuthorIdsRowWithDefaults() *PersonAuthorIdsRow`

NewPersonAuthorIdsRowWithDefaults instantiates a new PersonAuthorIdsRow object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetInvestigatorPersonId

`func (o *PersonAuthorIdsRow) GetInvestigatorPersonId() string`

GetInvestigatorPersonId returns the InvestigatorPersonId field if non-nil, zero value otherwise.

### GetInvestigatorPersonIdOk

`func (o *PersonAuthorIdsRow) GetInvestigatorPersonIdOk() (*string, bool)`

GetInvestigatorPersonIdOk returns a tuple with the InvestigatorPersonId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInvestigatorPersonId

`func (o *PersonAuthorIdsRow) SetInvestigatorPersonId(v string)`

SetInvestigatorPersonId sets InvestigatorPersonId field to given value.

### HasInvestigatorPersonId

`func (o *PersonAuthorIdsRow) HasInvestigatorPersonId() bool`

HasInvestigatorPersonId returns a boolean if a field has been set.

### SetInvestigatorPersonIdNil

`func (o *PersonAuthorIdsRow) SetInvestigatorPersonIdNil(b bool)`

 SetInvestigatorPersonIdNil sets the value for InvestigatorPersonId to be an explicit nil

### UnsetInvestigatorPersonId
`func (o *PersonAuthorIdsRow) UnsetInvestigatorPersonId()`

UnsetInvestigatorPersonId ensures that no value is present for InvestigatorPersonId, not even an explicit nil
### GetAid

`func (o *PersonAuthorIdsRow) GetAid() int32`

GetAid returns the Aid field if non-nil, zero value otherwise.

### GetAidOk

`func (o *PersonAuthorIdsRow) GetAidOk() (*int32, bool)`

GetAidOk returns a tuple with the Aid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAid

`func (o *PersonAuthorIdsRow) SetAid(v int32)`

SetAid sets Aid field to given value.

### HasAid

`func (o *PersonAuthorIdsRow) HasAid() bool`

HasAid returns a boolean if a field has been set.

### SetAidNil

`func (o *PersonAuthorIdsRow) SetAidNil(b bool)`

 SetAidNil sets the value for Aid to be an explicit nil

### UnsetAid
`func (o *PersonAuthorIdsRow) UnsetAid()`

UnsetAid ensures that no value is present for Aid, not even an explicit nil
### GetNLinkedBylines

`func (o *PersonAuthorIdsRow) GetNLinkedBylines() int32`

GetNLinkedBylines returns the NLinkedBylines field if non-nil, zero value otherwise.

### GetNLinkedBylinesOk

`func (o *PersonAuthorIdsRow) GetNLinkedBylinesOk() (*int32, bool)`

GetNLinkedBylinesOk returns a tuple with the NLinkedBylines field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNLinkedBylines

`func (o *PersonAuthorIdsRow) SetNLinkedBylines(v int32)`

SetNLinkedBylines sets NLinkedBylines field to given value.

### HasNLinkedBylines

`func (o *PersonAuthorIdsRow) HasNLinkedBylines() bool`

HasNLinkedBylines returns a boolean if a field has been set.

### SetNLinkedBylinesNil

`func (o *PersonAuthorIdsRow) SetNLinkedBylinesNil(b bool)`

 SetNLinkedBylinesNil sets the value for NLinkedBylines to be an explicit nil

### UnsetNLinkedBylines
`func (o *PersonAuthorIdsRow) UnsetNLinkedBylines()`

UnsetNLinkedBylines ensures that no value is present for NLinkedBylines, not even an explicit nil
### GetLinkBases

`func (o *PersonAuthorIdsRow) GetLinkBases() string`

GetLinkBases returns the LinkBases field if non-nil, zero value otherwise.

### GetLinkBasesOk

`func (o *PersonAuthorIdsRow) GetLinkBasesOk() (*string, bool)`

GetLinkBasesOk returns a tuple with the LinkBases field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLinkBases

`func (o *PersonAuthorIdsRow) SetLinkBases(v string)`

SetLinkBases sets LinkBases field to given value.

### HasLinkBases

`func (o *PersonAuthorIdsRow) HasLinkBases() bool`

HasLinkBases returns a boolean if a field has been set.

### SetLinkBasesNil

`func (o *PersonAuthorIdsRow) SetLinkBasesNil(b bool)`

 SetLinkBasesNil sets the value for LinkBases to be an explicit nil

### UnsetLinkBases
`func (o *PersonAuthorIdsRow) UnsetLinkBases()`

UnsetLinkBases ensures that no value is present for LinkBases, not even an explicit nil
### GetHIndex

`func (o *PersonAuthorIdsRow) GetHIndex() int32`

GetHIndex returns the HIndex field if non-nil, zero value otherwise.

### GetHIndexOk

`func (o *PersonAuthorIdsRow) GetHIndexOk() (*int32, bool)`

GetHIndexOk returns a tuple with the HIndex field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHIndex

`func (o *PersonAuthorIdsRow) SetHIndex(v int32)`

SetHIndex sets HIndex field to given value.

### HasHIndex

`func (o *PersonAuthorIdsRow) HasHIndex() bool`

HasHIndex returns a boolean if a field has been set.

### SetHIndexNil

`func (o *PersonAuthorIdsRow) SetHIndexNil(b bool)`

 SetHIndexNil sets the value for HIndex to be an explicit nil

### UnsetHIndex
`func (o *PersonAuthorIdsRow) UnsetHIndex()`

UnsetHIndex ensures that no value is present for HIndex, not even an explicit nil
### GetPaperNum

`func (o *PersonAuthorIdsRow) GetPaperNum() int32`

GetPaperNum returns the PaperNum field if non-nil, zero value otherwise.

### GetPaperNumOk

`func (o *PersonAuthorIdsRow) GetPaperNumOk() (*int32, bool)`

GetPaperNumOk returns a tuple with the PaperNum field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPaperNum

`func (o *PersonAuthorIdsRow) SetPaperNum(v int32)`

SetPaperNum sets PaperNum field to given value.

### HasPaperNum

`func (o *PersonAuthorIdsRow) HasPaperNum() bool`

HasPaperNum returns a boolean if a field has been set.

### SetPaperNumNil

`func (o *PersonAuthorIdsRow) SetPaperNumNil(b bool)`

 SetPaperNumNil sets the value for PaperNum to be an explicit nil

### UnsetPaperNum
`func (o *PersonAuthorIdsRow) UnsetPaperNum()`

UnsetPaperNum ensures that no value is present for PaperNum, not even an explicit nil
### GetBeginYear

`func (o *PersonAuthorIdsRow) GetBeginYear() int32`

GetBeginYear returns the BeginYear field if non-nil, zero value otherwise.

### GetBeginYearOk

`func (o *PersonAuthorIdsRow) GetBeginYearOk() (*int32, bool)`

GetBeginYearOk returns a tuple with the BeginYear field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBeginYear

`func (o *PersonAuthorIdsRow) SetBeginYear(v int32)`

SetBeginYear sets BeginYear field to given value.

### HasBeginYear

`func (o *PersonAuthorIdsRow) HasBeginYear() bool`

HasBeginYear returns a boolean if a field has been set.

### SetBeginYearNil

`func (o *PersonAuthorIdsRow) SetBeginYearNil(b bool)`

 SetBeginYearNil sets the value for BeginYear to be an explicit nil

### UnsetBeginYear
`func (o *PersonAuthorIdsRow) UnsetBeginYear()`

UnsetBeginYear ensures that no value is present for BeginYear, not even an explicit nil
### GetRecentYear

`func (o *PersonAuthorIdsRow) GetRecentYear() int32`

GetRecentYear returns the RecentYear field if non-nil, zero value otherwise.

### GetRecentYearOk

`func (o *PersonAuthorIdsRow) GetRecentYearOk() (*int32, bool)`

GetRecentYearOk returns a tuple with the RecentYear field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRecentYear

`func (o *PersonAuthorIdsRow) SetRecentYear(v int32)`

SetRecentYear sets RecentYear field to given value.

### HasRecentYear

`func (o *PersonAuthorIdsRow) HasRecentYear() bool`

HasRecentYear returns a boolean if a field has been set.

### SetRecentYearNil

`func (o *PersonAuthorIdsRow) SetRecentYearNil(b bool)`

 SetRecentYearNil sets the value for RecentYear to be an explicit nil

### UnsetRecentYear
`func (o *PersonAuthorIdsRow) UnsetRecentYear()`

UnsetRecentYear ensures that no value is present for RecentYear, not even an explicit nil
### GetNHeldPapersSameAid

`func (o *PersonAuthorIdsRow) GetNHeldPapersSameAid() int32`

GetNHeldPapersSameAid returns the NHeldPapersSameAid field if non-nil, zero value otherwise.

### GetNHeldPapersSameAidOk

`func (o *PersonAuthorIdsRow) GetNHeldPapersSameAidOk() (*int32, bool)`

GetNHeldPapersSameAidOk returns a tuple with the NHeldPapersSameAid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNHeldPapersSameAid

`func (o *PersonAuthorIdsRow) SetNHeldPapersSameAid(v int32)`

SetNHeldPapersSameAid sets NHeldPapersSameAid field to given value.

### HasNHeldPapersSameAid

`func (o *PersonAuthorIdsRow) HasNHeldPapersSameAid() bool`

HasNHeldPapersSameAid returns a boolean if a field has been set.

### SetNHeldPapersSameAidNil

`func (o *PersonAuthorIdsRow) SetNHeldPapersSameAidNil(b bool)`

 SetNHeldPapersSameAidNil sets the value for NHeldPapersSameAid to be an explicit nil

### UnsetNHeldPapersSameAid
`func (o *PersonAuthorIdsRow) UnsetNHeldPapersSameAid()`

UnsetNHeldPapersSameAid ensures that no value is present for NHeldPapersSameAid, not even an explicit nil
### GetNHeldPapersNotLinked

`func (o *PersonAuthorIdsRow) GetNHeldPapersNotLinked() int32`

GetNHeldPapersNotLinked returns the NHeldPapersNotLinked field if non-nil, zero value otherwise.

### GetNHeldPapersNotLinkedOk

`func (o *PersonAuthorIdsRow) GetNHeldPapersNotLinkedOk() (*int32, bool)`

GetNHeldPapersNotLinkedOk returns a tuple with the NHeldPapersNotLinked field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNHeldPapersNotLinked

`func (o *PersonAuthorIdsRow) SetNHeldPapersNotLinked(v int32)`

SetNHeldPapersNotLinked sets NHeldPapersNotLinked field to given value.

### HasNHeldPapersNotLinked

`func (o *PersonAuthorIdsRow) HasNHeldPapersNotLinked() bool`

HasNHeldPapersNotLinked returns a boolean if a field has been set.

### SetNHeldPapersNotLinkedNil

`func (o *PersonAuthorIdsRow) SetNHeldPapersNotLinkedNil(b bool)`

 SetNHeldPapersNotLinkedNil sets the value for NHeldPapersNotLinked to be an explicit nil

### UnsetNHeldPapersNotLinked
`func (o *PersonAuthorIdsRow) UnsetNHeldPapersNotLinked()`

UnsetNHeldPapersNotLinked ensures that no value is present for NHeldPapersNotLinked, not even an explicit nil
### GetReleaseId

`func (o *PersonAuthorIdsRow) GetReleaseId() string`

GetReleaseId returns the ReleaseId field if non-nil, zero value otherwise.

### GetReleaseIdOk

`func (o *PersonAuthorIdsRow) GetReleaseIdOk() (*string, bool)`

GetReleaseIdOk returns a tuple with the ReleaseId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReleaseId

`func (o *PersonAuthorIdsRow) SetReleaseId(v string)`

SetReleaseId sets ReleaseId field to given value.

### HasReleaseId

`func (o *PersonAuthorIdsRow) HasReleaseId() bool`

HasReleaseId returns a boolean if a field has been set.

### SetReleaseIdNil

`func (o *PersonAuthorIdsRow) SetReleaseIdNil(b bool)`

 SetReleaseIdNil sets the value for ReleaseId to be an explicit nil

### UnsetReleaseId
`func (o *PersonAuthorIdsRow) UnsetReleaseId()`

UnsetReleaseId ensures that no value is present for ReleaseId, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



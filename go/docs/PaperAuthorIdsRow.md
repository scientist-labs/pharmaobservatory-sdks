# PaperAuthorIdsRow

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Pmid** | Pointer to **NullableString** | The held paper&#39;s PubMed id: the entry key for the papers object type. | [optional] 
**AuthorSeq** | Pointer to **NullableInt32** | The byline position of the author on the paper, 1 for the first author. | [optional] 
**AuthorName** | Pointer to **NullableString** | The author&#39;s name as PubMed prints it on this byline. PKG supplies no name; this is not a name for the author id. | [optional] 
**Aid** | Pointer to **NullableInt32** | The PKG author id on this byline, never 0. A probabilistic identity, not an ORCID. | [optional] 
**HIndex** | Pointer to **NullableInt32** | PKG&#39;s h-index for the author id over all of PubMed, by the PKG release. | [optional] 
**PaperNum** | Pointer to **NullableInt32** | PKG&#39;s count of papers under the author id over all of PubMed. Differs from the number of papers the literature core holds under it. | [optional] 
**BeginYear** | Pointer to **NullableInt32** | The first publication year PKG records for the author id. | [optional] 
**RecentYear** | Pointer to **NullableInt32** | The most recent publication year PKG records for the author id. | [optional] 
**ReleaseId** | Pointer to **NullableString** | The PubMed Knowledge Graph release the id came from. | [optional] 

## Methods

### NewPaperAuthorIdsRow

`func NewPaperAuthorIdsRow() *PaperAuthorIdsRow`

NewPaperAuthorIdsRow instantiates a new PaperAuthorIdsRow object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPaperAuthorIdsRowWithDefaults

`func NewPaperAuthorIdsRowWithDefaults() *PaperAuthorIdsRow`

NewPaperAuthorIdsRowWithDefaults instantiates a new PaperAuthorIdsRow object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPmid

`func (o *PaperAuthorIdsRow) GetPmid() string`

GetPmid returns the Pmid field if non-nil, zero value otherwise.

### GetPmidOk

`func (o *PaperAuthorIdsRow) GetPmidOk() (*string, bool)`

GetPmidOk returns a tuple with the Pmid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPmid

`func (o *PaperAuthorIdsRow) SetPmid(v string)`

SetPmid sets Pmid field to given value.

### HasPmid

`func (o *PaperAuthorIdsRow) HasPmid() bool`

HasPmid returns a boolean if a field has been set.

### SetPmidNil

`func (o *PaperAuthorIdsRow) SetPmidNil(b bool)`

 SetPmidNil sets the value for Pmid to be an explicit nil

### UnsetPmid
`func (o *PaperAuthorIdsRow) UnsetPmid()`

UnsetPmid ensures that no value is present for Pmid, not even an explicit nil
### GetAuthorSeq

`func (o *PaperAuthorIdsRow) GetAuthorSeq() int32`

GetAuthorSeq returns the AuthorSeq field if non-nil, zero value otherwise.

### GetAuthorSeqOk

`func (o *PaperAuthorIdsRow) GetAuthorSeqOk() (*int32, bool)`

GetAuthorSeqOk returns a tuple with the AuthorSeq field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthorSeq

`func (o *PaperAuthorIdsRow) SetAuthorSeq(v int32)`

SetAuthorSeq sets AuthorSeq field to given value.

### HasAuthorSeq

`func (o *PaperAuthorIdsRow) HasAuthorSeq() bool`

HasAuthorSeq returns a boolean if a field has been set.

### SetAuthorSeqNil

`func (o *PaperAuthorIdsRow) SetAuthorSeqNil(b bool)`

 SetAuthorSeqNil sets the value for AuthorSeq to be an explicit nil

### UnsetAuthorSeq
`func (o *PaperAuthorIdsRow) UnsetAuthorSeq()`

UnsetAuthorSeq ensures that no value is present for AuthorSeq, not even an explicit nil
### GetAuthorName

`func (o *PaperAuthorIdsRow) GetAuthorName() string`

GetAuthorName returns the AuthorName field if non-nil, zero value otherwise.

### GetAuthorNameOk

`func (o *PaperAuthorIdsRow) GetAuthorNameOk() (*string, bool)`

GetAuthorNameOk returns a tuple with the AuthorName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthorName

`func (o *PaperAuthorIdsRow) SetAuthorName(v string)`

SetAuthorName sets AuthorName field to given value.

### HasAuthorName

`func (o *PaperAuthorIdsRow) HasAuthorName() bool`

HasAuthorName returns a boolean if a field has been set.

### SetAuthorNameNil

`func (o *PaperAuthorIdsRow) SetAuthorNameNil(b bool)`

 SetAuthorNameNil sets the value for AuthorName to be an explicit nil

### UnsetAuthorName
`func (o *PaperAuthorIdsRow) UnsetAuthorName()`

UnsetAuthorName ensures that no value is present for AuthorName, not even an explicit nil
### GetAid

`func (o *PaperAuthorIdsRow) GetAid() int32`

GetAid returns the Aid field if non-nil, zero value otherwise.

### GetAidOk

`func (o *PaperAuthorIdsRow) GetAidOk() (*int32, bool)`

GetAidOk returns a tuple with the Aid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAid

`func (o *PaperAuthorIdsRow) SetAid(v int32)`

SetAid sets Aid field to given value.

### HasAid

`func (o *PaperAuthorIdsRow) HasAid() bool`

HasAid returns a boolean if a field has been set.

### SetAidNil

`func (o *PaperAuthorIdsRow) SetAidNil(b bool)`

 SetAidNil sets the value for Aid to be an explicit nil

### UnsetAid
`func (o *PaperAuthorIdsRow) UnsetAid()`

UnsetAid ensures that no value is present for Aid, not even an explicit nil
### GetHIndex

`func (o *PaperAuthorIdsRow) GetHIndex() int32`

GetHIndex returns the HIndex field if non-nil, zero value otherwise.

### GetHIndexOk

`func (o *PaperAuthorIdsRow) GetHIndexOk() (*int32, bool)`

GetHIndexOk returns a tuple with the HIndex field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHIndex

`func (o *PaperAuthorIdsRow) SetHIndex(v int32)`

SetHIndex sets HIndex field to given value.

### HasHIndex

`func (o *PaperAuthorIdsRow) HasHIndex() bool`

HasHIndex returns a boolean if a field has been set.

### SetHIndexNil

`func (o *PaperAuthorIdsRow) SetHIndexNil(b bool)`

 SetHIndexNil sets the value for HIndex to be an explicit nil

### UnsetHIndex
`func (o *PaperAuthorIdsRow) UnsetHIndex()`

UnsetHIndex ensures that no value is present for HIndex, not even an explicit nil
### GetPaperNum

`func (o *PaperAuthorIdsRow) GetPaperNum() int32`

GetPaperNum returns the PaperNum field if non-nil, zero value otherwise.

### GetPaperNumOk

`func (o *PaperAuthorIdsRow) GetPaperNumOk() (*int32, bool)`

GetPaperNumOk returns a tuple with the PaperNum field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPaperNum

`func (o *PaperAuthorIdsRow) SetPaperNum(v int32)`

SetPaperNum sets PaperNum field to given value.

### HasPaperNum

`func (o *PaperAuthorIdsRow) HasPaperNum() bool`

HasPaperNum returns a boolean if a field has been set.

### SetPaperNumNil

`func (o *PaperAuthorIdsRow) SetPaperNumNil(b bool)`

 SetPaperNumNil sets the value for PaperNum to be an explicit nil

### UnsetPaperNum
`func (o *PaperAuthorIdsRow) UnsetPaperNum()`

UnsetPaperNum ensures that no value is present for PaperNum, not even an explicit nil
### GetBeginYear

`func (o *PaperAuthorIdsRow) GetBeginYear() int32`

GetBeginYear returns the BeginYear field if non-nil, zero value otherwise.

### GetBeginYearOk

`func (o *PaperAuthorIdsRow) GetBeginYearOk() (*int32, bool)`

GetBeginYearOk returns a tuple with the BeginYear field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBeginYear

`func (o *PaperAuthorIdsRow) SetBeginYear(v int32)`

SetBeginYear sets BeginYear field to given value.

### HasBeginYear

`func (o *PaperAuthorIdsRow) HasBeginYear() bool`

HasBeginYear returns a boolean if a field has been set.

### SetBeginYearNil

`func (o *PaperAuthorIdsRow) SetBeginYearNil(b bool)`

 SetBeginYearNil sets the value for BeginYear to be an explicit nil

### UnsetBeginYear
`func (o *PaperAuthorIdsRow) UnsetBeginYear()`

UnsetBeginYear ensures that no value is present for BeginYear, not even an explicit nil
### GetRecentYear

`func (o *PaperAuthorIdsRow) GetRecentYear() int32`

GetRecentYear returns the RecentYear field if non-nil, zero value otherwise.

### GetRecentYearOk

`func (o *PaperAuthorIdsRow) GetRecentYearOk() (*int32, bool)`

GetRecentYearOk returns a tuple with the RecentYear field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRecentYear

`func (o *PaperAuthorIdsRow) SetRecentYear(v int32)`

SetRecentYear sets RecentYear field to given value.

### HasRecentYear

`func (o *PaperAuthorIdsRow) HasRecentYear() bool`

HasRecentYear returns a boolean if a field has been set.

### SetRecentYearNil

`func (o *PaperAuthorIdsRow) SetRecentYearNil(b bool)`

 SetRecentYearNil sets the value for RecentYear to be an explicit nil

### UnsetRecentYear
`func (o *PaperAuthorIdsRow) UnsetRecentYear()`

UnsetRecentYear ensures that no value is present for RecentYear, not even an explicit nil
### GetReleaseId

`func (o *PaperAuthorIdsRow) GetReleaseId() string`

GetReleaseId returns the ReleaseId field if non-nil, zero value otherwise.

### GetReleaseIdOk

`func (o *PaperAuthorIdsRow) GetReleaseIdOk() (*string, bool)`

GetReleaseIdOk returns a tuple with the ReleaseId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReleaseId

`func (o *PaperAuthorIdsRow) SetReleaseId(v string)`

SetReleaseId sets ReleaseId field to given value.

### HasReleaseId

`func (o *PaperAuthorIdsRow) HasReleaseId() bool`

HasReleaseId returns a boolean if a field has been set.

### SetReleaseIdNil

`func (o *PaperAuthorIdsRow) SetReleaseIdNil(b bool)`

 SetReleaseIdNil sets the value for ReleaseId to be an explicit nil

### UnsetReleaseId
`func (o *PaperAuthorIdsRow) UnsetReleaseId()`

UnsetReleaseId ensures that no value is present for ReleaseId, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



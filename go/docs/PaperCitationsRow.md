# PaperCitationsRow

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Pmid** | Pointer to **NullableString** | The held paper&#39;s PubMed id: the entry key for the papers object type. | [optional] 
**Direction** | Pointer to **NullableString** | cites when other_pmid is a paper pmid cites; cited_by when other_pmid cites pmid. | [optional] 
**OtherPmid** | Pointer to **NullableString** | The PubMed id of the paper at the other end of the citation. | [optional] 
**OtherHeld** | Pointer to **NullableBool** | True when the literature core holds the other paper, so its title, journal, year and study design are filled. | [optional] 
**OtherTitle** | Pointer to **NullableString** | The other paper&#39;s title when held; null otherwise. | [optional] 
**OtherJournal** | Pointer to **NullableString** | The other paper&#39;s journal title when held; null otherwise. | [optional] 
**OtherPubYear** | Pointer to **NullableInt32** | The other paper&#39;s publication year when held; null otherwise. | [optional] 
**OtherEvidenceType** | Pointer to **NullableString** | The other paper&#39;s study-design label when held; null otherwise. | [optional] 
**ReleaseId** | Pointer to **NullableString** | The PubMed Knowledge Graph release the edge came from. | [optional] 

## Methods

### NewPaperCitationsRow

`func NewPaperCitationsRow() *PaperCitationsRow`

NewPaperCitationsRow instantiates a new PaperCitationsRow object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPaperCitationsRowWithDefaults

`func NewPaperCitationsRowWithDefaults() *PaperCitationsRow`

NewPaperCitationsRowWithDefaults instantiates a new PaperCitationsRow object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPmid

`func (o *PaperCitationsRow) GetPmid() string`

GetPmid returns the Pmid field if non-nil, zero value otherwise.

### GetPmidOk

`func (o *PaperCitationsRow) GetPmidOk() (*string, bool)`

GetPmidOk returns a tuple with the Pmid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPmid

`func (o *PaperCitationsRow) SetPmid(v string)`

SetPmid sets Pmid field to given value.

### HasPmid

`func (o *PaperCitationsRow) HasPmid() bool`

HasPmid returns a boolean if a field has been set.

### SetPmidNil

`func (o *PaperCitationsRow) SetPmidNil(b bool)`

 SetPmidNil sets the value for Pmid to be an explicit nil

### UnsetPmid
`func (o *PaperCitationsRow) UnsetPmid()`

UnsetPmid ensures that no value is present for Pmid, not even an explicit nil
### GetDirection

`func (o *PaperCitationsRow) GetDirection() string`

GetDirection returns the Direction field if non-nil, zero value otherwise.

### GetDirectionOk

`func (o *PaperCitationsRow) GetDirectionOk() (*string, bool)`

GetDirectionOk returns a tuple with the Direction field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDirection

`func (o *PaperCitationsRow) SetDirection(v string)`

SetDirection sets Direction field to given value.

### HasDirection

`func (o *PaperCitationsRow) HasDirection() bool`

HasDirection returns a boolean if a field has been set.

### SetDirectionNil

`func (o *PaperCitationsRow) SetDirectionNil(b bool)`

 SetDirectionNil sets the value for Direction to be an explicit nil

### UnsetDirection
`func (o *PaperCitationsRow) UnsetDirection()`

UnsetDirection ensures that no value is present for Direction, not even an explicit nil
### GetOtherPmid

`func (o *PaperCitationsRow) GetOtherPmid() string`

GetOtherPmid returns the OtherPmid field if non-nil, zero value otherwise.

### GetOtherPmidOk

`func (o *PaperCitationsRow) GetOtherPmidOk() (*string, bool)`

GetOtherPmidOk returns a tuple with the OtherPmid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOtherPmid

`func (o *PaperCitationsRow) SetOtherPmid(v string)`

SetOtherPmid sets OtherPmid field to given value.

### HasOtherPmid

`func (o *PaperCitationsRow) HasOtherPmid() bool`

HasOtherPmid returns a boolean if a field has been set.

### SetOtherPmidNil

`func (o *PaperCitationsRow) SetOtherPmidNil(b bool)`

 SetOtherPmidNil sets the value for OtherPmid to be an explicit nil

### UnsetOtherPmid
`func (o *PaperCitationsRow) UnsetOtherPmid()`

UnsetOtherPmid ensures that no value is present for OtherPmid, not even an explicit nil
### GetOtherHeld

`func (o *PaperCitationsRow) GetOtherHeld() bool`

GetOtherHeld returns the OtherHeld field if non-nil, zero value otherwise.

### GetOtherHeldOk

`func (o *PaperCitationsRow) GetOtherHeldOk() (*bool, bool)`

GetOtherHeldOk returns a tuple with the OtherHeld field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOtherHeld

`func (o *PaperCitationsRow) SetOtherHeld(v bool)`

SetOtherHeld sets OtherHeld field to given value.

### HasOtherHeld

`func (o *PaperCitationsRow) HasOtherHeld() bool`

HasOtherHeld returns a boolean if a field has been set.

### SetOtherHeldNil

`func (o *PaperCitationsRow) SetOtherHeldNil(b bool)`

 SetOtherHeldNil sets the value for OtherHeld to be an explicit nil

### UnsetOtherHeld
`func (o *PaperCitationsRow) UnsetOtherHeld()`

UnsetOtherHeld ensures that no value is present for OtherHeld, not even an explicit nil
### GetOtherTitle

`func (o *PaperCitationsRow) GetOtherTitle() string`

GetOtherTitle returns the OtherTitle field if non-nil, zero value otherwise.

### GetOtherTitleOk

`func (o *PaperCitationsRow) GetOtherTitleOk() (*string, bool)`

GetOtherTitleOk returns a tuple with the OtherTitle field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOtherTitle

`func (o *PaperCitationsRow) SetOtherTitle(v string)`

SetOtherTitle sets OtherTitle field to given value.

### HasOtherTitle

`func (o *PaperCitationsRow) HasOtherTitle() bool`

HasOtherTitle returns a boolean if a field has been set.

### SetOtherTitleNil

`func (o *PaperCitationsRow) SetOtherTitleNil(b bool)`

 SetOtherTitleNil sets the value for OtherTitle to be an explicit nil

### UnsetOtherTitle
`func (o *PaperCitationsRow) UnsetOtherTitle()`

UnsetOtherTitle ensures that no value is present for OtherTitle, not even an explicit nil
### GetOtherJournal

`func (o *PaperCitationsRow) GetOtherJournal() string`

GetOtherJournal returns the OtherJournal field if non-nil, zero value otherwise.

### GetOtherJournalOk

`func (o *PaperCitationsRow) GetOtherJournalOk() (*string, bool)`

GetOtherJournalOk returns a tuple with the OtherJournal field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOtherJournal

`func (o *PaperCitationsRow) SetOtherJournal(v string)`

SetOtherJournal sets OtherJournal field to given value.

### HasOtherJournal

`func (o *PaperCitationsRow) HasOtherJournal() bool`

HasOtherJournal returns a boolean if a field has been set.

### SetOtherJournalNil

`func (o *PaperCitationsRow) SetOtherJournalNil(b bool)`

 SetOtherJournalNil sets the value for OtherJournal to be an explicit nil

### UnsetOtherJournal
`func (o *PaperCitationsRow) UnsetOtherJournal()`

UnsetOtherJournal ensures that no value is present for OtherJournal, not even an explicit nil
### GetOtherPubYear

`func (o *PaperCitationsRow) GetOtherPubYear() int32`

GetOtherPubYear returns the OtherPubYear field if non-nil, zero value otherwise.

### GetOtherPubYearOk

`func (o *PaperCitationsRow) GetOtherPubYearOk() (*int32, bool)`

GetOtherPubYearOk returns a tuple with the OtherPubYear field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOtherPubYear

`func (o *PaperCitationsRow) SetOtherPubYear(v int32)`

SetOtherPubYear sets OtherPubYear field to given value.

### HasOtherPubYear

`func (o *PaperCitationsRow) HasOtherPubYear() bool`

HasOtherPubYear returns a boolean if a field has been set.

### SetOtherPubYearNil

`func (o *PaperCitationsRow) SetOtherPubYearNil(b bool)`

 SetOtherPubYearNil sets the value for OtherPubYear to be an explicit nil

### UnsetOtherPubYear
`func (o *PaperCitationsRow) UnsetOtherPubYear()`

UnsetOtherPubYear ensures that no value is present for OtherPubYear, not even an explicit nil
### GetOtherEvidenceType

`func (o *PaperCitationsRow) GetOtherEvidenceType() string`

GetOtherEvidenceType returns the OtherEvidenceType field if non-nil, zero value otherwise.

### GetOtherEvidenceTypeOk

`func (o *PaperCitationsRow) GetOtherEvidenceTypeOk() (*string, bool)`

GetOtherEvidenceTypeOk returns a tuple with the OtherEvidenceType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOtherEvidenceType

`func (o *PaperCitationsRow) SetOtherEvidenceType(v string)`

SetOtherEvidenceType sets OtherEvidenceType field to given value.

### HasOtherEvidenceType

`func (o *PaperCitationsRow) HasOtherEvidenceType() bool`

HasOtherEvidenceType returns a boolean if a field has been set.

### SetOtherEvidenceTypeNil

`func (o *PaperCitationsRow) SetOtherEvidenceTypeNil(b bool)`

 SetOtherEvidenceTypeNil sets the value for OtherEvidenceType to be an explicit nil

### UnsetOtherEvidenceType
`func (o *PaperCitationsRow) UnsetOtherEvidenceType()`

UnsetOtherEvidenceType ensures that no value is present for OtherEvidenceType, not even an explicit nil
### GetReleaseId

`func (o *PaperCitationsRow) GetReleaseId() string`

GetReleaseId returns the ReleaseId field if non-nil, zero value otherwise.

### GetReleaseIdOk

`func (o *PaperCitationsRow) GetReleaseIdOk() (*string, bool)`

GetReleaseIdOk returns a tuple with the ReleaseId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReleaseId

`func (o *PaperCitationsRow) SetReleaseId(v string)`

SetReleaseId sets ReleaseId field to given value.

### HasReleaseId

`func (o *PaperCitationsRow) HasReleaseId() bool`

HasReleaseId returns a boolean if a field has been set.

### SetReleaseIdNil

`func (o *PaperCitationsRow) SetReleaseIdNil(b bool)`

 SetReleaseIdNil sets the value for ReleaseId to be an explicit nil

### UnsetReleaseId
`func (o *PaperCitationsRow) UnsetReleaseId()`

UnsetReleaseId ensures that no value is present for ReleaseId, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



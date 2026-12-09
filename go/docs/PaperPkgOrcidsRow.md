# PaperPkgOrcidsRow

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Pmid** | Pointer to **NullableString** | The held paper&#39;s PubMed id: the entry key for the papers object type. | [optional] 
**AuthorSeq** | Pointer to **NullableInt32** | The 1-based author position on the byline. | [optional] 
**BylineName** | Pointer to **NullableString** | The author&#39;s name as the byline gives it. | [optional] 
**PkgOrcid** | Pointer to **NullableString** | The ORCID iD PubMed Knowledge Graph names at this position: ORCID via PKG, a lower tier than nlm_orcid. | [optional] 
**NlmOrcid** | Pointer to **NullableString** | The ORCID the NLM XML carries on this byline, null when it carries none. Never merged with pkg_orcid. | [optional] 
**NlmRelation** | Pointer to **NullableString** | nlm_absent when the byline has no NLM ORCID, nlm_same when it equals pkg_orcid, nlm_differs when it differs. | [optional] 
**ReleaseId** | Pointer to **NullableString** | The PubMed Knowledge Graph release the row came from. | [optional] 

## Methods

### NewPaperPkgOrcidsRow

`func NewPaperPkgOrcidsRow() *PaperPkgOrcidsRow`

NewPaperPkgOrcidsRow instantiates a new PaperPkgOrcidsRow object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPaperPkgOrcidsRowWithDefaults

`func NewPaperPkgOrcidsRowWithDefaults() *PaperPkgOrcidsRow`

NewPaperPkgOrcidsRowWithDefaults instantiates a new PaperPkgOrcidsRow object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPmid

`func (o *PaperPkgOrcidsRow) GetPmid() string`

GetPmid returns the Pmid field if non-nil, zero value otherwise.

### GetPmidOk

`func (o *PaperPkgOrcidsRow) GetPmidOk() (*string, bool)`

GetPmidOk returns a tuple with the Pmid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPmid

`func (o *PaperPkgOrcidsRow) SetPmid(v string)`

SetPmid sets Pmid field to given value.

### HasPmid

`func (o *PaperPkgOrcidsRow) HasPmid() bool`

HasPmid returns a boolean if a field has been set.

### SetPmidNil

`func (o *PaperPkgOrcidsRow) SetPmidNil(b bool)`

 SetPmidNil sets the value for Pmid to be an explicit nil

### UnsetPmid
`func (o *PaperPkgOrcidsRow) UnsetPmid()`

UnsetPmid ensures that no value is present for Pmid, not even an explicit nil
### GetAuthorSeq

`func (o *PaperPkgOrcidsRow) GetAuthorSeq() int32`

GetAuthorSeq returns the AuthorSeq field if non-nil, zero value otherwise.

### GetAuthorSeqOk

`func (o *PaperPkgOrcidsRow) GetAuthorSeqOk() (*int32, bool)`

GetAuthorSeqOk returns a tuple with the AuthorSeq field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthorSeq

`func (o *PaperPkgOrcidsRow) SetAuthorSeq(v int32)`

SetAuthorSeq sets AuthorSeq field to given value.

### HasAuthorSeq

`func (o *PaperPkgOrcidsRow) HasAuthorSeq() bool`

HasAuthorSeq returns a boolean if a field has been set.

### SetAuthorSeqNil

`func (o *PaperPkgOrcidsRow) SetAuthorSeqNil(b bool)`

 SetAuthorSeqNil sets the value for AuthorSeq to be an explicit nil

### UnsetAuthorSeq
`func (o *PaperPkgOrcidsRow) UnsetAuthorSeq()`

UnsetAuthorSeq ensures that no value is present for AuthorSeq, not even an explicit nil
### GetBylineName

`func (o *PaperPkgOrcidsRow) GetBylineName() string`

GetBylineName returns the BylineName field if non-nil, zero value otherwise.

### GetBylineNameOk

`func (o *PaperPkgOrcidsRow) GetBylineNameOk() (*string, bool)`

GetBylineNameOk returns a tuple with the BylineName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBylineName

`func (o *PaperPkgOrcidsRow) SetBylineName(v string)`

SetBylineName sets BylineName field to given value.

### HasBylineName

`func (o *PaperPkgOrcidsRow) HasBylineName() bool`

HasBylineName returns a boolean if a field has been set.

### SetBylineNameNil

`func (o *PaperPkgOrcidsRow) SetBylineNameNil(b bool)`

 SetBylineNameNil sets the value for BylineName to be an explicit nil

### UnsetBylineName
`func (o *PaperPkgOrcidsRow) UnsetBylineName()`

UnsetBylineName ensures that no value is present for BylineName, not even an explicit nil
### GetPkgOrcid

`func (o *PaperPkgOrcidsRow) GetPkgOrcid() string`

GetPkgOrcid returns the PkgOrcid field if non-nil, zero value otherwise.

### GetPkgOrcidOk

`func (o *PaperPkgOrcidsRow) GetPkgOrcidOk() (*string, bool)`

GetPkgOrcidOk returns a tuple with the PkgOrcid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPkgOrcid

`func (o *PaperPkgOrcidsRow) SetPkgOrcid(v string)`

SetPkgOrcid sets PkgOrcid field to given value.

### HasPkgOrcid

`func (o *PaperPkgOrcidsRow) HasPkgOrcid() bool`

HasPkgOrcid returns a boolean if a field has been set.

### SetPkgOrcidNil

`func (o *PaperPkgOrcidsRow) SetPkgOrcidNil(b bool)`

 SetPkgOrcidNil sets the value for PkgOrcid to be an explicit nil

### UnsetPkgOrcid
`func (o *PaperPkgOrcidsRow) UnsetPkgOrcid()`

UnsetPkgOrcid ensures that no value is present for PkgOrcid, not even an explicit nil
### GetNlmOrcid

`func (o *PaperPkgOrcidsRow) GetNlmOrcid() string`

GetNlmOrcid returns the NlmOrcid field if non-nil, zero value otherwise.

### GetNlmOrcidOk

`func (o *PaperPkgOrcidsRow) GetNlmOrcidOk() (*string, bool)`

GetNlmOrcidOk returns a tuple with the NlmOrcid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNlmOrcid

`func (o *PaperPkgOrcidsRow) SetNlmOrcid(v string)`

SetNlmOrcid sets NlmOrcid field to given value.

### HasNlmOrcid

`func (o *PaperPkgOrcidsRow) HasNlmOrcid() bool`

HasNlmOrcid returns a boolean if a field has been set.

### SetNlmOrcidNil

`func (o *PaperPkgOrcidsRow) SetNlmOrcidNil(b bool)`

 SetNlmOrcidNil sets the value for NlmOrcid to be an explicit nil

### UnsetNlmOrcid
`func (o *PaperPkgOrcidsRow) UnsetNlmOrcid()`

UnsetNlmOrcid ensures that no value is present for NlmOrcid, not even an explicit nil
### GetNlmRelation

`func (o *PaperPkgOrcidsRow) GetNlmRelation() string`

GetNlmRelation returns the NlmRelation field if non-nil, zero value otherwise.

### GetNlmRelationOk

`func (o *PaperPkgOrcidsRow) GetNlmRelationOk() (*string, bool)`

GetNlmRelationOk returns a tuple with the NlmRelation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNlmRelation

`func (o *PaperPkgOrcidsRow) SetNlmRelation(v string)`

SetNlmRelation sets NlmRelation field to given value.

### HasNlmRelation

`func (o *PaperPkgOrcidsRow) HasNlmRelation() bool`

HasNlmRelation returns a boolean if a field has been set.

### SetNlmRelationNil

`func (o *PaperPkgOrcidsRow) SetNlmRelationNil(b bool)`

 SetNlmRelationNil sets the value for NlmRelation to be an explicit nil

### UnsetNlmRelation
`func (o *PaperPkgOrcidsRow) UnsetNlmRelation()`

UnsetNlmRelation ensures that no value is present for NlmRelation, not even an explicit nil
### GetReleaseId

`func (o *PaperPkgOrcidsRow) GetReleaseId() string`

GetReleaseId returns the ReleaseId field if non-nil, zero value otherwise.

### GetReleaseIdOk

`func (o *PaperPkgOrcidsRow) GetReleaseIdOk() (*string, bool)`

GetReleaseIdOk returns a tuple with the ReleaseId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReleaseId

`func (o *PaperPkgOrcidsRow) SetReleaseId(v string)`

SetReleaseId sets ReleaseId field to given value.

### HasReleaseId

`func (o *PaperPkgOrcidsRow) HasReleaseId() bool`

HasReleaseId returns a boolean if a field has been set.

### SetReleaseIdNil

`func (o *PaperPkgOrcidsRow) SetReleaseIdNil(b bool)`

 SetReleaseIdNil sets the value for ReleaseId to be an explicit nil

### UnsetReleaseId
`func (o *PaperPkgOrcidsRow) UnsetReleaseId()`

UnsetReleaseId ensures that no value is present for ReleaseId, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



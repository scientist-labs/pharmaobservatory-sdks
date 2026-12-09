# PapersRow

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Pmid** | Pointer to **NullableString** | The PubMed id: the entry key for the papers object type. | [optional] 
**Title** | Pointer to **NullableString** | The paper&#39;s title. | [optional] 
**JournalTitle** | Pointer to **NullableString** | The journal&#39;s title. | [optional] 
**PubYear** | Pointer to **NullableInt32** | The publication year. | [optional] 
**EvidenceType** | Pointer to **NullableString** | The paper&#39;s study-design label, one normalized publication type by study-design priority. | [optional] 
**NCites** | Pointer to **NullableInt32** | How many papers this paper cites, as PubMed Knowledge Graph holds the edges; null when it holds no edge for the paper. | [optional] 
**NCitesHeld** | Pointer to **NullableInt32** | Of n_cites, how many cited papers the literature core holds; null when PubMed Knowledge Graph holds no edge for the paper. | [optional] 
**NCitedBy** | Pointer to **NullableInt32** | How many papers cite this paper, as PubMed Knowledge Graph holds the edges; null when it holds no edge for the paper. | [optional] 
**NCitedByHeld** | Pointer to **NullableInt32** | Of n_cited_by, how many citing papers the literature core holds; null when PubMed Knowledge Graph holds no edge for the paper. | [optional] 

## Methods

### NewPapersRow

`func NewPapersRow() *PapersRow`

NewPapersRow instantiates a new PapersRow object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPapersRowWithDefaults

`func NewPapersRowWithDefaults() *PapersRow`

NewPapersRowWithDefaults instantiates a new PapersRow object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPmid

`func (o *PapersRow) GetPmid() string`

GetPmid returns the Pmid field if non-nil, zero value otherwise.

### GetPmidOk

`func (o *PapersRow) GetPmidOk() (*string, bool)`

GetPmidOk returns a tuple with the Pmid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPmid

`func (o *PapersRow) SetPmid(v string)`

SetPmid sets Pmid field to given value.

### HasPmid

`func (o *PapersRow) HasPmid() bool`

HasPmid returns a boolean if a field has been set.

### SetPmidNil

`func (o *PapersRow) SetPmidNil(b bool)`

 SetPmidNil sets the value for Pmid to be an explicit nil

### UnsetPmid
`func (o *PapersRow) UnsetPmid()`

UnsetPmid ensures that no value is present for Pmid, not even an explicit nil
### GetTitle

`func (o *PapersRow) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *PapersRow) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *PapersRow) SetTitle(v string)`

SetTitle sets Title field to given value.

### HasTitle

`func (o *PapersRow) HasTitle() bool`

HasTitle returns a boolean if a field has been set.

### SetTitleNil

`func (o *PapersRow) SetTitleNil(b bool)`

 SetTitleNil sets the value for Title to be an explicit nil

### UnsetTitle
`func (o *PapersRow) UnsetTitle()`

UnsetTitle ensures that no value is present for Title, not even an explicit nil
### GetJournalTitle

`func (o *PapersRow) GetJournalTitle() string`

GetJournalTitle returns the JournalTitle field if non-nil, zero value otherwise.

### GetJournalTitleOk

`func (o *PapersRow) GetJournalTitleOk() (*string, bool)`

GetJournalTitleOk returns a tuple with the JournalTitle field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetJournalTitle

`func (o *PapersRow) SetJournalTitle(v string)`

SetJournalTitle sets JournalTitle field to given value.

### HasJournalTitle

`func (o *PapersRow) HasJournalTitle() bool`

HasJournalTitle returns a boolean if a field has been set.

### SetJournalTitleNil

`func (o *PapersRow) SetJournalTitleNil(b bool)`

 SetJournalTitleNil sets the value for JournalTitle to be an explicit nil

### UnsetJournalTitle
`func (o *PapersRow) UnsetJournalTitle()`

UnsetJournalTitle ensures that no value is present for JournalTitle, not even an explicit nil
### GetPubYear

`func (o *PapersRow) GetPubYear() int32`

GetPubYear returns the PubYear field if non-nil, zero value otherwise.

### GetPubYearOk

`func (o *PapersRow) GetPubYearOk() (*int32, bool)`

GetPubYearOk returns a tuple with the PubYear field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPubYear

`func (o *PapersRow) SetPubYear(v int32)`

SetPubYear sets PubYear field to given value.

### HasPubYear

`func (o *PapersRow) HasPubYear() bool`

HasPubYear returns a boolean if a field has been set.

### SetPubYearNil

`func (o *PapersRow) SetPubYearNil(b bool)`

 SetPubYearNil sets the value for PubYear to be an explicit nil

### UnsetPubYear
`func (o *PapersRow) UnsetPubYear()`

UnsetPubYear ensures that no value is present for PubYear, not even an explicit nil
### GetEvidenceType

`func (o *PapersRow) GetEvidenceType() string`

GetEvidenceType returns the EvidenceType field if non-nil, zero value otherwise.

### GetEvidenceTypeOk

`func (o *PapersRow) GetEvidenceTypeOk() (*string, bool)`

GetEvidenceTypeOk returns a tuple with the EvidenceType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEvidenceType

`func (o *PapersRow) SetEvidenceType(v string)`

SetEvidenceType sets EvidenceType field to given value.

### HasEvidenceType

`func (o *PapersRow) HasEvidenceType() bool`

HasEvidenceType returns a boolean if a field has been set.

### SetEvidenceTypeNil

`func (o *PapersRow) SetEvidenceTypeNil(b bool)`

 SetEvidenceTypeNil sets the value for EvidenceType to be an explicit nil

### UnsetEvidenceType
`func (o *PapersRow) UnsetEvidenceType()`

UnsetEvidenceType ensures that no value is present for EvidenceType, not even an explicit nil
### GetNCites

`func (o *PapersRow) GetNCites() int32`

GetNCites returns the NCites field if non-nil, zero value otherwise.

### GetNCitesOk

`func (o *PapersRow) GetNCitesOk() (*int32, bool)`

GetNCitesOk returns a tuple with the NCites field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNCites

`func (o *PapersRow) SetNCites(v int32)`

SetNCites sets NCites field to given value.

### HasNCites

`func (o *PapersRow) HasNCites() bool`

HasNCites returns a boolean if a field has been set.

### SetNCitesNil

`func (o *PapersRow) SetNCitesNil(b bool)`

 SetNCitesNil sets the value for NCites to be an explicit nil

### UnsetNCites
`func (o *PapersRow) UnsetNCites()`

UnsetNCites ensures that no value is present for NCites, not even an explicit nil
### GetNCitesHeld

`func (o *PapersRow) GetNCitesHeld() int32`

GetNCitesHeld returns the NCitesHeld field if non-nil, zero value otherwise.

### GetNCitesHeldOk

`func (o *PapersRow) GetNCitesHeldOk() (*int32, bool)`

GetNCitesHeldOk returns a tuple with the NCitesHeld field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNCitesHeld

`func (o *PapersRow) SetNCitesHeld(v int32)`

SetNCitesHeld sets NCitesHeld field to given value.

### HasNCitesHeld

`func (o *PapersRow) HasNCitesHeld() bool`

HasNCitesHeld returns a boolean if a field has been set.

### SetNCitesHeldNil

`func (o *PapersRow) SetNCitesHeldNil(b bool)`

 SetNCitesHeldNil sets the value for NCitesHeld to be an explicit nil

### UnsetNCitesHeld
`func (o *PapersRow) UnsetNCitesHeld()`

UnsetNCitesHeld ensures that no value is present for NCitesHeld, not even an explicit nil
### GetNCitedBy

`func (o *PapersRow) GetNCitedBy() int32`

GetNCitedBy returns the NCitedBy field if non-nil, zero value otherwise.

### GetNCitedByOk

`func (o *PapersRow) GetNCitedByOk() (*int32, bool)`

GetNCitedByOk returns a tuple with the NCitedBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNCitedBy

`func (o *PapersRow) SetNCitedBy(v int32)`

SetNCitedBy sets NCitedBy field to given value.

### HasNCitedBy

`func (o *PapersRow) HasNCitedBy() bool`

HasNCitedBy returns a boolean if a field has been set.

### SetNCitedByNil

`func (o *PapersRow) SetNCitedByNil(b bool)`

 SetNCitedByNil sets the value for NCitedBy to be an explicit nil

### UnsetNCitedBy
`func (o *PapersRow) UnsetNCitedBy()`

UnsetNCitedBy ensures that no value is present for NCitedBy, not even an explicit nil
### GetNCitedByHeld

`func (o *PapersRow) GetNCitedByHeld() int32`

GetNCitedByHeld returns the NCitedByHeld field if non-nil, zero value otherwise.

### GetNCitedByHeldOk

`func (o *PapersRow) GetNCitedByHeldOk() (*int32, bool)`

GetNCitedByHeldOk returns a tuple with the NCitedByHeld field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNCitedByHeld

`func (o *PapersRow) SetNCitedByHeld(v int32)`

SetNCitedByHeld sets NCitedByHeld field to given value.

### HasNCitedByHeld

`func (o *PapersRow) HasNCitedByHeld() bool`

HasNCitedByHeld returns a boolean if a field has been set.

### SetNCitedByHeldNil

`func (o *PapersRow) SetNCitedByHeldNil(b bool)`

 SetNCitedByHeldNil sets the value for NCitedByHeld to be an explicit nil

### UnsetNCitedByHeld
`func (o *PapersRow) UnsetNCitedByHeld()`

UnsetNCitedByHeld ensures that no value is present for NCitedByHeld, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



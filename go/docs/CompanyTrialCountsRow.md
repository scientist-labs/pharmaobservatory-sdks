# CompanyTrialCountsRow

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CompanyId** | Pointer to **NullableString** | Company level: the company the row is about; the entry key for the companies object type. | [optional] 
**NumTrialsAll** | Pointer to **NullableInt64** | ClinicalTrials.gov plus WHO ICTRP trials the company&#39;s organizations lead or collaborate on. Null for a caller without the WHO ICTRP licence; see withheld_columns. | [optional] 
**NumLeadTrialsAll** | Pointer to **NullableInt64** | ClinicalTrials.gov plus WHO ICTRP trials the company&#39;s organizations lead. Null for a caller without the WHO ICTRP licence; see withheld_columns. | [optional] 
**NumCollaboratorTrialsAll** | Pointer to **NullableInt64** | ClinicalTrials.gov plus WHO ICTRP trials the company&#39;s organizations collaborate on. Null for a caller without the WHO ICTRP licence; see withheld_columns. | [optional] 

## Methods

### NewCompanyTrialCountsRow

`func NewCompanyTrialCountsRow() *CompanyTrialCountsRow`

NewCompanyTrialCountsRow instantiates a new CompanyTrialCountsRow object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCompanyTrialCountsRowWithDefaults

`func NewCompanyTrialCountsRowWithDefaults() *CompanyTrialCountsRow`

NewCompanyTrialCountsRowWithDefaults instantiates a new CompanyTrialCountsRow object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCompanyId

`func (o *CompanyTrialCountsRow) GetCompanyId() string`

GetCompanyId returns the CompanyId field if non-nil, zero value otherwise.

### GetCompanyIdOk

`func (o *CompanyTrialCountsRow) GetCompanyIdOk() (*string, bool)`

GetCompanyIdOk returns a tuple with the CompanyId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCompanyId

`func (o *CompanyTrialCountsRow) SetCompanyId(v string)`

SetCompanyId sets CompanyId field to given value.

### HasCompanyId

`func (o *CompanyTrialCountsRow) HasCompanyId() bool`

HasCompanyId returns a boolean if a field has been set.

### SetCompanyIdNil

`func (o *CompanyTrialCountsRow) SetCompanyIdNil(b bool)`

 SetCompanyIdNil sets the value for CompanyId to be an explicit nil

### UnsetCompanyId
`func (o *CompanyTrialCountsRow) UnsetCompanyId()`

UnsetCompanyId ensures that no value is present for CompanyId, not even an explicit nil
### GetNumTrialsAll

`func (o *CompanyTrialCountsRow) GetNumTrialsAll() int64`

GetNumTrialsAll returns the NumTrialsAll field if non-nil, zero value otherwise.

### GetNumTrialsAllOk

`func (o *CompanyTrialCountsRow) GetNumTrialsAllOk() (*int64, bool)`

GetNumTrialsAllOk returns a tuple with the NumTrialsAll field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNumTrialsAll

`func (o *CompanyTrialCountsRow) SetNumTrialsAll(v int64)`

SetNumTrialsAll sets NumTrialsAll field to given value.

### HasNumTrialsAll

`func (o *CompanyTrialCountsRow) HasNumTrialsAll() bool`

HasNumTrialsAll returns a boolean if a field has been set.

### SetNumTrialsAllNil

`func (o *CompanyTrialCountsRow) SetNumTrialsAllNil(b bool)`

 SetNumTrialsAllNil sets the value for NumTrialsAll to be an explicit nil

### UnsetNumTrialsAll
`func (o *CompanyTrialCountsRow) UnsetNumTrialsAll()`

UnsetNumTrialsAll ensures that no value is present for NumTrialsAll, not even an explicit nil
### GetNumLeadTrialsAll

`func (o *CompanyTrialCountsRow) GetNumLeadTrialsAll() int64`

GetNumLeadTrialsAll returns the NumLeadTrialsAll field if non-nil, zero value otherwise.

### GetNumLeadTrialsAllOk

`func (o *CompanyTrialCountsRow) GetNumLeadTrialsAllOk() (*int64, bool)`

GetNumLeadTrialsAllOk returns a tuple with the NumLeadTrialsAll field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNumLeadTrialsAll

`func (o *CompanyTrialCountsRow) SetNumLeadTrialsAll(v int64)`

SetNumLeadTrialsAll sets NumLeadTrialsAll field to given value.

### HasNumLeadTrialsAll

`func (o *CompanyTrialCountsRow) HasNumLeadTrialsAll() bool`

HasNumLeadTrialsAll returns a boolean if a field has been set.

### SetNumLeadTrialsAllNil

`func (o *CompanyTrialCountsRow) SetNumLeadTrialsAllNil(b bool)`

 SetNumLeadTrialsAllNil sets the value for NumLeadTrialsAll to be an explicit nil

### UnsetNumLeadTrialsAll
`func (o *CompanyTrialCountsRow) UnsetNumLeadTrialsAll()`

UnsetNumLeadTrialsAll ensures that no value is present for NumLeadTrialsAll, not even an explicit nil
### GetNumCollaboratorTrialsAll

`func (o *CompanyTrialCountsRow) GetNumCollaboratorTrialsAll() int64`

GetNumCollaboratorTrialsAll returns the NumCollaboratorTrialsAll field if non-nil, zero value otherwise.

### GetNumCollaboratorTrialsAllOk

`func (o *CompanyTrialCountsRow) GetNumCollaboratorTrialsAllOk() (*int64, bool)`

GetNumCollaboratorTrialsAllOk returns a tuple with the NumCollaboratorTrialsAll field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNumCollaboratorTrialsAll

`func (o *CompanyTrialCountsRow) SetNumCollaboratorTrialsAll(v int64)`

SetNumCollaboratorTrialsAll sets NumCollaboratorTrialsAll field to given value.

### HasNumCollaboratorTrialsAll

`func (o *CompanyTrialCountsRow) HasNumCollaboratorTrialsAll() bool`

HasNumCollaboratorTrialsAll returns a boolean if a field has been set.

### SetNumCollaboratorTrialsAllNil

`func (o *CompanyTrialCountsRow) SetNumCollaboratorTrialsAllNil(b bool)`

 SetNumCollaboratorTrialsAllNil sets the value for NumCollaboratorTrialsAll to be an explicit nil

### UnsetNumCollaboratorTrialsAll
`func (o *CompanyTrialCountsRow) UnsetNumCollaboratorTrialsAll()`

UnsetNumCollaboratorTrialsAll ensures that no value is present for NumCollaboratorTrialsAll, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



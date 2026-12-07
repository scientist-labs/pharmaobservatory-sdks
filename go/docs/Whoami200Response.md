# Whoami200Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Ok** | **bool** |  | 
**Sub** | **string** |  | 
**Roles** | **[]string** |  | 
**Name** | Pointer to **interface{}** |  | [optional] 
**Email** | Pointer to **interface{}** |  | [optional] 
**Organization** | Pointer to **interface{}** |  | [optional] 
**Plan** | Pointer to **interface{}** |  | [optional] 
**Limits** | Pointer to [**Whoami200ResponseLimits**](Whoami200ResponseLimits.md) |  | [optional] 
**Quota** | Pointer to [**Whoami200ResponseQuota**](Whoami200ResponseQuota.md) |  | [optional] 

## Methods

### NewWhoami200Response

`func NewWhoami200Response(ok bool, sub string, roles []string, ) *Whoami200Response`

NewWhoami200Response instantiates a new Whoami200Response object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewWhoami200ResponseWithDefaults

`func NewWhoami200ResponseWithDefaults() *Whoami200Response`

NewWhoami200ResponseWithDefaults instantiates a new Whoami200Response object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetOk

`func (o *Whoami200Response) GetOk() bool`

GetOk returns the Ok field if non-nil, zero value otherwise.

### GetOkOk

`func (o *Whoami200Response) GetOkOk() (*bool, bool)`

GetOkOk returns a tuple with the Ok field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOk

`func (o *Whoami200Response) SetOk(v bool)`

SetOk sets Ok field to given value.


### GetSub

`func (o *Whoami200Response) GetSub() string`

GetSub returns the Sub field if non-nil, zero value otherwise.

### GetSubOk

`func (o *Whoami200Response) GetSubOk() (*string, bool)`

GetSubOk returns a tuple with the Sub field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSub

`func (o *Whoami200Response) SetSub(v string)`

SetSub sets Sub field to given value.


### GetRoles

`func (o *Whoami200Response) GetRoles() []string`

GetRoles returns the Roles field if non-nil, zero value otherwise.

### GetRolesOk

`func (o *Whoami200Response) GetRolesOk() (*[]string, bool)`

GetRolesOk returns a tuple with the Roles field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRoles

`func (o *Whoami200Response) SetRoles(v []string)`

SetRoles sets Roles field to given value.


### GetName

`func (o *Whoami200Response) GetName() interface{}`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *Whoami200Response) GetNameOk() (*interface{}, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *Whoami200Response) SetName(v interface{})`

SetName sets Name field to given value.

### HasName

`func (o *Whoami200Response) HasName() bool`

HasName returns a boolean if a field has been set.

### SetNameNil

`func (o *Whoami200Response) SetNameNil(b bool)`

 SetNameNil sets the value for Name to be an explicit nil

### UnsetName
`func (o *Whoami200Response) UnsetName()`

UnsetName ensures that no value is present for Name, not even an explicit nil
### GetEmail

`func (o *Whoami200Response) GetEmail() interface{}`

GetEmail returns the Email field if non-nil, zero value otherwise.

### GetEmailOk

`func (o *Whoami200Response) GetEmailOk() (*interface{}, bool)`

GetEmailOk returns a tuple with the Email field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmail

`func (o *Whoami200Response) SetEmail(v interface{})`

SetEmail sets Email field to given value.

### HasEmail

`func (o *Whoami200Response) HasEmail() bool`

HasEmail returns a boolean if a field has been set.

### SetEmailNil

`func (o *Whoami200Response) SetEmailNil(b bool)`

 SetEmailNil sets the value for Email to be an explicit nil

### UnsetEmail
`func (o *Whoami200Response) UnsetEmail()`

UnsetEmail ensures that no value is present for Email, not even an explicit nil
### GetOrganization

`func (o *Whoami200Response) GetOrganization() interface{}`

GetOrganization returns the Organization field if non-nil, zero value otherwise.

### GetOrganizationOk

`func (o *Whoami200Response) GetOrganizationOk() (*interface{}, bool)`

GetOrganizationOk returns a tuple with the Organization field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrganization

`func (o *Whoami200Response) SetOrganization(v interface{})`

SetOrganization sets Organization field to given value.

### HasOrganization

`func (o *Whoami200Response) HasOrganization() bool`

HasOrganization returns a boolean if a field has been set.

### SetOrganizationNil

`func (o *Whoami200Response) SetOrganizationNil(b bool)`

 SetOrganizationNil sets the value for Organization to be an explicit nil

### UnsetOrganization
`func (o *Whoami200Response) UnsetOrganization()`

UnsetOrganization ensures that no value is present for Organization, not even an explicit nil
### GetPlan

`func (o *Whoami200Response) GetPlan() interface{}`

GetPlan returns the Plan field if non-nil, zero value otherwise.

### GetPlanOk

`func (o *Whoami200Response) GetPlanOk() (*interface{}, bool)`

GetPlanOk returns a tuple with the Plan field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlan

`func (o *Whoami200Response) SetPlan(v interface{})`

SetPlan sets Plan field to given value.

### HasPlan

`func (o *Whoami200Response) HasPlan() bool`

HasPlan returns a boolean if a field has been set.

### SetPlanNil

`func (o *Whoami200Response) SetPlanNil(b bool)`

 SetPlanNil sets the value for Plan to be an explicit nil

### UnsetPlan
`func (o *Whoami200Response) UnsetPlan()`

UnsetPlan ensures that no value is present for Plan, not even an explicit nil
### GetLimits

`func (o *Whoami200Response) GetLimits() Whoami200ResponseLimits`

GetLimits returns the Limits field if non-nil, zero value otherwise.

### GetLimitsOk

`func (o *Whoami200Response) GetLimitsOk() (*Whoami200ResponseLimits, bool)`

GetLimitsOk returns a tuple with the Limits field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLimits

`func (o *Whoami200Response) SetLimits(v Whoami200ResponseLimits)`

SetLimits sets Limits field to given value.

### HasLimits

`func (o *Whoami200Response) HasLimits() bool`

HasLimits returns a boolean if a field has been set.

### GetQuota

`func (o *Whoami200Response) GetQuota() Whoami200ResponseQuota`

GetQuota returns the Quota field if non-nil, zero value otherwise.

### GetQuotaOk

`func (o *Whoami200Response) GetQuotaOk() (*Whoami200ResponseQuota, bool)`

GetQuotaOk returns a tuple with the Quota field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQuota

`func (o *Whoami200Response) SetQuota(v Whoami200ResponseQuota)`

SetQuota sets Quota field to given value.

### HasQuota

`func (o *Whoami200Response) HasQuota() bool`

HasQuota returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



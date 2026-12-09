# InvestigatorDisqualificationsRow

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**InvestigatorPersonId** | Pointer to **NullableString** | The investigator&#39;s resolved person key, the id in the web page address (/people/&lt;id&gt;). The entry key of the investigators object type. | [optional] 
**DisqualificationId** | Pointer to **NullableString** | The listed proceeding&#39;s id (a hash of the listed name and the FDA center). | [optional] 
**ListedName** | Pointer to **NullableString** | The investigator&#39;s name as the FDA list files it (&#39;last, first, degree&#39;). | [optional] 
**City** | Pointer to **NullableString** | The city FDA lists for the investigator (null when the list gives none). | [optional] 
**State** | Pointer to **NullableString** | The state FDA lists for the investigator, as filed. | [optional] 
**Center** | Pointer to **NullableString** | The FDA center that ran the proceeding, as filed (CDER, CBER, CDRH or CVM). | [optional] 
**StatusLabel** | Pointer to **NullableString** | The proceeding&#39;s status exactly as the FDA lists it, without the footnote marker. | [optional] 
**StatusGroup** | Pointer to **NullableString** | A grouping of status_label for filtering: disqualified (Disqualified, Totally Restricted), restricted, restrictions_removed, reinstated, not_disqualified, adequate_assurances or other. | [optional] 
**StatusDate** | Pointer to **NullableString** | The date of the status (null when the list gives none). | [optional] 
**NidpoeDate** | Pointer to **NullableString** | The date the notice of initiation of disqualification proceedings and opportunity to explain (NIDPOE) was issued. | [optional] 
**NidpoeUrl** | Pointer to **NullableString** | A link to the NIDPOE letter on the FDA website. | [optional] 
**NoohDate** | Pointer to **NullableString** | The date the notice of opportunity for hearing (NOOH) was issued. | [optional] 
**NoohUrl** | Pointer to **NullableString** | A link to the NOOH letter on the FDA website. | [optional] 
**CommissionerDecisionDate** | Pointer to **NullableString** | The date of the Commissioner&#39;s decision. | [optional] 
**CommissionerDecisionUrl** | Pointer to **NullableString** | A link to the Commissioner&#39;s decision on the FDA website. | [optional] 
**MatchTier** | Pointer to **NullableString** | How the listed investigator was matched to the person: curated (a reviewer recorded the decision), high (one person has this name and the listed city agrees), medium (several people share the name and exactly one agrees with the listed city, or the match used a middle-initial-tolerant name), low (a bare-name match that reaches exactly one person, nothing corroborates it). An ambiguous or unresolved name has no person and no row here. | [optional] 
**MatchBasis** | Pointer to **NullableString** | Why the tier holds: decision for curated; the strongest city evidence that agreed (site_city, npi_city; at medium prefixed strict_ or loose_ for the name rung), or for low name_only or name_only_state (the state agrees, the city does not). | [optional] 
**SourceUrl** | Pointer to **NullableString** | A link to the FDA proceedings page. | [optional] 

## Methods

### NewInvestigatorDisqualificationsRow

`func NewInvestigatorDisqualificationsRow() *InvestigatorDisqualificationsRow`

NewInvestigatorDisqualificationsRow instantiates a new InvestigatorDisqualificationsRow object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInvestigatorDisqualificationsRowWithDefaults

`func NewInvestigatorDisqualificationsRowWithDefaults() *InvestigatorDisqualificationsRow`

NewInvestigatorDisqualificationsRowWithDefaults instantiates a new InvestigatorDisqualificationsRow object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetInvestigatorPersonId

`func (o *InvestigatorDisqualificationsRow) GetInvestigatorPersonId() string`

GetInvestigatorPersonId returns the InvestigatorPersonId field if non-nil, zero value otherwise.

### GetInvestigatorPersonIdOk

`func (o *InvestigatorDisqualificationsRow) GetInvestigatorPersonIdOk() (*string, bool)`

GetInvestigatorPersonIdOk returns a tuple with the InvestigatorPersonId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInvestigatorPersonId

`func (o *InvestigatorDisqualificationsRow) SetInvestigatorPersonId(v string)`

SetInvestigatorPersonId sets InvestigatorPersonId field to given value.

### HasInvestigatorPersonId

`func (o *InvestigatorDisqualificationsRow) HasInvestigatorPersonId() bool`

HasInvestigatorPersonId returns a boolean if a field has been set.

### SetInvestigatorPersonIdNil

`func (o *InvestigatorDisqualificationsRow) SetInvestigatorPersonIdNil(b bool)`

 SetInvestigatorPersonIdNil sets the value for InvestigatorPersonId to be an explicit nil

### UnsetInvestigatorPersonId
`func (o *InvestigatorDisqualificationsRow) UnsetInvestigatorPersonId()`

UnsetInvestigatorPersonId ensures that no value is present for InvestigatorPersonId, not even an explicit nil
### GetDisqualificationId

`func (o *InvestigatorDisqualificationsRow) GetDisqualificationId() string`

GetDisqualificationId returns the DisqualificationId field if non-nil, zero value otherwise.

### GetDisqualificationIdOk

`func (o *InvestigatorDisqualificationsRow) GetDisqualificationIdOk() (*string, bool)`

GetDisqualificationIdOk returns a tuple with the DisqualificationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisqualificationId

`func (o *InvestigatorDisqualificationsRow) SetDisqualificationId(v string)`

SetDisqualificationId sets DisqualificationId field to given value.

### HasDisqualificationId

`func (o *InvestigatorDisqualificationsRow) HasDisqualificationId() bool`

HasDisqualificationId returns a boolean if a field has been set.

### SetDisqualificationIdNil

`func (o *InvestigatorDisqualificationsRow) SetDisqualificationIdNil(b bool)`

 SetDisqualificationIdNil sets the value for DisqualificationId to be an explicit nil

### UnsetDisqualificationId
`func (o *InvestigatorDisqualificationsRow) UnsetDisqualificationId()`

UnsetDisqualificationId ensures that no value is present for DisqualificationId, not even an explicit nil
### GetListedName

`func (o *InvestigatorDisqualificationsRow) GetListedName() string`

GetListedName returns the ListedName field if non-nil, zero value otherwise.

### GetListedNameOk

`func (o *InvestigatorDisqualificationsRow) GetListedNameOk() (*string, bool)`

GetListedNameOk returns a tuple with the ListedName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetListedName

`func (o *InvestigatorDisqualificationsRow) SetListedName(v string)`

SetListedName sets ListedName field to given value.

### HasListedName

`func (o *InvestigatorDisqualificationsRow) HasListedName() bool`

HasListedName returns a boolean if a field has been set.

### SetListedNameNil

`func (o *InvestigatorDisqualificationsRow) SetListedNameNil(b bool)`

 SetListedNameNil sets the value for ListedName to be an explicit nil

### UnsetListedName
`func (o *InvestigatorDisqualificationsRow) UnsetListedName()`

UnsetListedName ensures that no value is present for ListedName, not even an explicit nil
### GetCity

`func (o *InvestigatorDisqualificationsRow) GetCity() string`

GetCity returns the City field if non-nil, zero value otherwise.

### GetCityOk

`func (o *InvestigatorDisqualificationsRow) GetCityOk() (*string, bool)`

GetCityOk returns a tuple with the City field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCity

`func (o *InvestigatorDisqualificationsRow) SetCity(v string)`

SetCity sets City field to given value.

### HasCity

`func (o *InvestigatorDisqualificationsRow) HasCity() bool`

HasCity returns a boolean if a field has been set.

### SetCityNil

`func (o *InvestigatorDisqualificationsRow) SetCityNil(b bool)`

 SetCityNil sets the value for City to be an explicit nil

### UnsetCity
`func (o *InvestigatorDisqualificationsRow) UnsetCity()`

UnsetCity ensures that no value is present for City, not even an explicit nil
### GetState

`func (o *InvestigatorDisqualificationsRow) GetState() string`

GetState returns the State field if non-nil, zero value otherwise.

### GetStateOk

`func (o *InvestigatorDisqualificationsRow) GetStateOk() (*string, bool)`

GetStateOk returns a tuple with the State field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetState

`func (o *InvestigatorDisqualificationsRow) SetState(v string)`

SetState sets State field to given value.

### HasState

`func (o *InvestigatorDisqualificationsRow) HasState() bool`

HasState returns a boolean if a field has been set.

### SetStateNil

`func (o *InvestigatorDisqualificationsRow) SetStateNil(b bool)`

 SetStateNil sets the value for State to be an explicit nil

### UnsetState
`func (o *InvestigatorDisqualificationsRow) UnsetState()`

UnsetState ensures that no value is present for State, not even an explicit nil
### GetCenter

`func (o *InvestigatorDisqualificationsRow) GetCenter() string`

GetCenter returns the Center field if non-nil, zero value otherwise.

### GetCenterOk

`func (o *InvestigatorDisqualificationsRow) GetCenterOk() (*string, bool)`

GetCenterOk returns a tuple with the Center field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCenter

`func (o *InvestigatorDisqualificationsRow) SetCenter(v string)`

SetCenter sets Center field to given value.

### HasCenter

`func (o *InvestigatorDisqualificationsRow) HasCenter() bool`

HasCenter returns a boolean if a field has been set.

### SetCenterNil

`func (o *InvestigatorDisqualificationsRow) SetCenterNil(b bool)`

 SetCenterNil sets the value for Center to be an explicit nil

### UnsetCenter
`func (o *InvestigatorDisqualificationsRow) UnsetCenter()`

UnsetCenter ensures that no value is present for Center, not even an explicit nil
### GetStatusLabel

`func (o *InvestigatorDisqualificationsRow) GetStatusLabel() string`

GetStatusLabel returns the StatusLabel field if non-nil, zero value otherwise.

### GetStatusLabelOk

`func (o *InvestigatorDisqualificationsRow) GetStatusLabelOk() (*string, bool)`

GetStatusLabelOk returns a tuple with the StatusLabel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatusLabel

`func (o *InvestigatorDisqualificationsRow) SetStatusLabel(v string)`

SetStatusLabel sets StatusLabel field to given value.

### HasStatusLabel

`func (o *InvestigatorDisqualificationsRow) HasStatusLabel() bool`

HasStatusLabel returns a boolean if a field has been set.

### SetStatusLabelNil

`func (o *InvestigatorDisqualificationsRow) SetStatusLabelNil(b bool)`

 SetStatusLabelNil sets the value for StatusLabel to be an explicit nil

### UnsetStatusLabel
`func (o *InvestigatorDisqualificationsRow) UnsetStatusLabel()`

UnsetStatusLabel ensures that no value is present for StatusLabel, not even an explicit nil
### GetStatusGroup

`func (o *InvestigatorDisqualificationsRow) GetStatusGroup() string`

GetStatusGroup returns the StatusGroup field if non-nil, zero value otherwise.

### GetStatusGroupOk

`func (o *InvestigatorDisqualificationsRow) GetStatusGroupOk() (*string, bool)`

GetStatusGroupOk returns a tuple with the StatusGroup field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatusGroup

`func (o *InvestigatorDisqualificationsRow) SetStatusGroup(v string)`

SetStatusGroup sets StatusGroup field to given value.

### HasStatusGroup

`func (o *InvestigatorDisqualificationsRow) HasStatusGroup() bool`

HasStatusGroup returns a boolean if a field has been set.

### SetStatusGroupNil

`func (o *InvestigatorDisqualificationsRow) SetStatusGroupNil(b bool)`

 SetStatusGroupNil sets the value for StatusGroup to be an explicit nil

### UnsetStatusGroup
`func (o *InvestigatorDisqualificationsRow) UnsetStatusGroup()`

UnsetStatusGroup ensures that no value is present for StatusGroup, not even an explicit nil
### GetStatusDate

`func (o *InvestigatorDisqualificationsRow) GetStatusDate() string`

GetStatusDate returns the StatusDate field if non-nil, zero value otherwise.

### GetStatusDateOk

`func (o *InvestigatorDisqualificationsRow) GetStatusDateOk() (*string, bool)`

GetStatusDateOk returns a tuple with the StatusDate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatusDate

`func (o *InvestigatorDisqualificationsRow) SetStatusDate(v string)`

SetStatusDate sets StatusDate field to given value.

### HasStatusDate

`func (o *InvestigatorDisqualificationsRow) HasStatusDate() bool`

HasStatusDate returns a boolean if a field has been set.

### SetStatusDateNil

`func (o *InvestigatorDisqualificationsRow) SetStatusDateNil(b bool)`

 SetStatusDateNil sets the value for StatusDate to be an explicit nil

### UnsetStatusDate
`func (o *InvestigatorDisqualificationsRow) UnsetStatusDate()`

UnsetStatusDate ensures that no value is present for StatusDate, not even an explicit nil
### GetNidpoeDate

`func (o *InvestigatorDisqualificationsRow) GetNidpoeDate() string`

GetNidpoeDate returns the NidpoeDate field if non-nil, zero value otherwise.

### GetNidpoeDateOk

`func (o *InvestigatorDisqualificationsRow) GetNidpoeDateOk() (*string, bool)`

GetNidpoeDateOk returns a tuple with the NidpoeDate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNidpoeDate

`func (o *InvestigatorDisqualificationsRow) SetNidpoeDate(v string)`

SetNidpoeDate sets NidpoeDate field to given value.

### HasNidpoeDate

`func (o *InvestigatorDisqualificationsRow) HasNidpoeDate() bool`

HasNidpoeDate returns a boolean if a field has been set.

### SetNidpoeDateNil

`func (o *InvestigatorDisqualificationsRow) SetNidpoeDateNil(b bool)`

 SetNidpoeDateNil sets the value for NidpoeDate to be an explicit nil

### UnsetNidpoeDate
`func (o *InvestigatorDisqualificationsRow) UnsetNidpoeDate()`

UnsetNidpoeDate ensures that no value is present for NidpoeDate, not even an explicit nil
### GetNidpoeUrl

`func (o *InvestigatorDisqualificationsRow) GetNidpoeUrl() string`

GetNidpoeUrl returns the NidpoeUrl field if non-nil, zero value otherwise.

### GetNidpoeUrlOk

`func (o *InvestigatorDisqualificationsRow) GetNidpoeUrlOk() (*string, bool)`

GetNidpoeUrlOk returns a tuple with the NidpoeUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNidpoeUrl

`func (o *InvestigatorDisqualificationsRow) SetNidpoeUrl(v string)`

SetNidpoeUrl sets NidpoeUrl field to given value.

### HasNidpoeUrl

`func (o *InvestigatorDisqualificationsRow) HasNidpoeUrl() bool`

HasNidpoeUrl returns a boolean if a field has been set.

### SetNidpoeUrlNil

`func (o *InvestigatorDisqualificationsRow) SetNidpoeUrlNil(b bool)`

 SetNidpoeUrlNil sets the value for NidpoeUrl to be an explicit nil

### UnsetNidpoeUrl
`func (o *InvestigatorDisqualificationsRow) UnsetNidpoeUrl()`

UnsetNidpoeUrl ensures that no value is present for NidpoeUrl, not even an explicit nil
### GetNoohDate

`func (o *InvestigatorDisqualificationsRow) GetNoohDate() string`

GetNoohDate returns the NoohDate field if non-nil, zero value otherwise.

### GetNoohDateOk

`func (o *InvestigatorDisqualificationsRow) GetNoohDateOk() (*string, bool)`

GetNoohDateOk returns a tuple with the NoohDate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNoohDate

`func (o *InvestigatorDisqualificationsRow) SetNoohDate(v string)`

SetNoohDate sets NoohDate field to given value.

### HasNoohDate

`func (o *InvestigatorDisqualificationsRow) HasNoohDate() bool`

HasNoohDate returns a boolean if a field has been set.

### SetNoohDateNil

`func (o *InvestigatorDisqualificationsRow) SetNoohDateNil(b bool)`

 SetNoohDateNil sets the value for NoohDate to be an explicit nil

### UnsetNoohDate
`func (o *InvestigatorDisqualificationsRow) UnsetNoohDate()`

UnsetNoohDate ensures that no value is present for NoohDate, not even an explicit nil
### GetNoohUrl

`func (o *InvestigatorDisqualificationsRow) GetNoohUrl() string`

GetNoohUrl returns the NoohUrl field if non-nil, zero value otherwise.

### GetNoohUrlOk

`func (o *InvestigatorDisqualificationsRow) GetNoohUrlOk() (*string, bool)`

GetNoohUrlOk returns a tuple with the NoohUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNoohUrl

`func (o *InvestigatorDisqualificationsRow) SetNoohUrl(v string)`

SetNoohUrl sets NoohUrl field to given value.

### HasNoohUrl

`func (o *InvestigatorDisqualificationsRow) HasNoohUrl() bool`

HasNoohUrl returns a boolean if a field has been set.

### SetNoohUrlNil

`func (o *InvestigatorDisqualificationsRow) SetNoohUrlNil(b bool)`

 SetNoohUrlNil sets the value for NoohUrl to be an explicit nil

### UnsetNoohUrl
`func (o *InvestigatorDisqualificationsRow) UnsetNoohUrl()`

UnsetNoohUrl ensures that no value is present for NoohUrl, not even an explicit nil
### GetCommissionerDecisionDate

`func (o *InvestigatorDisqualificationsRow) GetCommissionerDecisionDate() string`

GetCommissionerDecisionDate returns the CommissionerDecisionDate field if non-nil, zero value otherwise.

### GetCommissionerDecisionDateOk

`func (o *InvestigatorDisqualificationsRow) GetCommissionerDecisionDateOk() (*string, bool)`

GetCommissionerDecisionDateOk returns a tuple with the CommissionerDecisionDate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCommissionerDecisionDate

`func (o *InvestigatorDisqualificationsRow) SetCommissionerDecisionDate(v string)`

SetCommissionerDecisionDate sets CommissionerDecisionDate field to given value.

### HasCommissionerDecisionDate

`func (o *InvestigatorDisqualificationsRow) HasCommissionerDecisionDate() bool`

HasCommissionerDecisionDate returns a boolean if a field has been set.

### SetCommissionerDecisionDateNil

`func (o *InvestigatorDisqualificationsRow) SetCommissionerDecisionDateNil(b bool)`

 SetCommissionerDecisionDateNil sets the value for CommissionerDecisionDate to be an explicit nil

### UnsetCommissionerDecisionDate
`func (o *InvestigatorDisqualificationsRow) UnsetCommissionerDecisionDate()`

UnsetCommissionerDecisionDate ensures that no value is present for CommissionerDecisionDate, not even an explicit nil
### GetCommissionerDecisionUrl

`func (o *InvestigatorDisqualificationsRow) GetCommissionerDecisionUrl() string`

GetCommissionerDecisionUrl returns the CommissionerDecisionUrl field if non-nil, zero value otherwise.

### GetCommissionerDecisionUrlOk

`func (o *InvestigatorDisqualificationsRow) GetCommissionerDecisionUrlOk() (*string, bool)`

GetCommissionerDecisionUrlOk returns a tuple with the CommissionerDecisionUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCommissionerDecisionUrl

`func (o *InvestigatorDisqualificationsRow) SetCommissionerDecisionUrl(v string)`

SetCommissionerDecisionUrl sets CommissionerDecisionUrl field to given value.

### HasCommissionerDecisionUrl

`func (o *InvestigatorDisqualificationsRow) HasCommissionerDecisionUrl() bool`

HasCommissionerDecisionUrl returns a boolean if a field has been set.

### SetCommissionerDecisionUrlNil

`func (o *InvestigatorDisqualificationsRow) SetCommissionerDecisionUrlNil(b bool)`

 SetCommissionerDecisionUrlNil sets the value for CommissionerDecisionUrl to be an explicit nil

### UnsetCommissionerDecisionUrl
`func (o *InvestigatorDisqualificationsRow) UnsetCommissionerDecisionUrl()`

UnsetCommissionerDecisionUrl ensures that no value is present for CommissionerDecisionUrl, not even an explicit nil
### GetMatchTier

`func (o *InvestigatorDisqualificationsRow) GetMatchTier() string`

GetMatchTier returns the MatchTier field if non-nil, zero value otherwise.

### GetMatchTierOk

`func (o *InvestigatorDisqualificationsRow) GetMatchTierOk() (*string, bool)`

GetMatchTierOk returns a tuple with the MatchTier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMatchTier

`func (o *InvestigatorDisqualificationsRow) SetMatchTier(v string)`

SetMatchTier sets MatchTier field to given value.

### HasMatchTier

`func (o *InvestigatorDisqualificationsRow) HasMatchTier() bool`

HasMatchTier returns a boolean if a field has been set.

### SetMatchTierNil

`func (o *InvestigatorDisqualificationsRow) SetMatchTierNil(b bool)`

 SetMatchTierNil sets the value for MatchTier to be an explicit nil

### UnsetMatchTier
`func (o *InvestigatorDisqualificationsRow) UnsetMatchTier()`

UnsetMatchTier ensures that no value is present for MatchTier, not even an explicit nil
### GetMatchBasis

`func (o *InvestigatorDisqualificationsRow) GetMatchBasis() string`

GetMatchBasis returns the MatchBasis field if non-nil, zero value otherwise.

### GetMatchBasisOk

`func (o *InvestigatorDisqualificationsRow) GetMatchBasisOk() (*string, bool)`

GetMatchBasisOk returns a tuple with the MatchBasis field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMatchBasis

`func (o *InvestigatorDisqualificationsRow) SetMatchBasis(v string)`

SetMatchBasis sets MatchBasis field to given value.

### HasMatchBasis

`func (o *InvestigatorDisqualificationsRow) HasMatchBasis() bool`

HasMatchBasis returns a boolean if a field has been set.

### SetMatchBasisNil

`func (o *InvestigatorDisqualificationsRow) SetMatchBasisNil(b bool)`

 SetMatchBasisNil sets the value for MatchBasis to be an explicit nil

### UnsetMatchBasis
`func (o *InvestigatorDisqualificationsRow) UnsetMatchBasis()`

UnsetMatchBasis ensures that no value is present for MatchBasis, not even an explicit nil
### GetSourceUrl

`func (o *InvestigatorDisqualificationsRow) GetSourceUrl() string`

GetSourceUrl returns the SourceUrl field if non-nil, zero value otherwise.

### GetSourceUrlOk

`func (o *InvestigatorDisqualificationsRow) GetSourceUrlOk() (*string, bool)`

GetSourceUrlOk returns a tuple with the SourceUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceUrl

`func (o *InvestigatorDisqualificationsRow) SetSourceUrl(v string)`

SetSourceUrl sets SourceUrl field to given value.

### HasSourceUrl

`func (o *InvestigatorDisqualificationsRow) HasSourceUrl() bool`

HasSourceUrl returns a boolean if a field has been set.

### SetSourceUrlNil

`func (o *InvestigatorDisqualificationsRow) SetSourceUrlNil(b bool)`

 SetSourceUrlNil sets the value for SourceUrl to be an explicit nil

### UnsetSourceUrl
`func (o *InvestigatorDisqualificationsRow) UnsetSourceUrl()`

UnsetSourceUrl ensures that no value is present for SourceUrl, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



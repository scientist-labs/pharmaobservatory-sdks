# FdaDisqualificationProceedingsRow

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DisqualificationId** | Pointer to **NullableString** | The listed proceeding&#39;s id (a hash of the listed name and the FDA center). | [optional] 
**ListedName** | Pointer to **NullableString** | The investigator&#39;s name as the FDA list files it (&#39;last, first, degree&#39;). | [optional] 
**City** | Pointer to **NullableString** | The city FDA lists for the investigator (null when the list gives none). | [optional] 
**State** | Pointer to **NullableString** | The state FDA lists for the investigator, as filed (a few rows carry a Canadian province or a malformed value). | [optional] 
**Center** | Pointer to **NullableString** | The FDA center that ran the proceeding, as filed. | [optional] 
**Status** | Pointer to **NullableString** | The status exactly as filed, including a trailing footnote marker where the list carries one. | [optional] 
**StatusLabel** | Pointer to **NullableString** | The status without the footnote marker. | [optional] 
**StatusGroup** | Pointer to **NullableString** | A grouping of status_label for filtering: disqualified (Disqualified, Totally Restricted), restricted, restrictions_removed, reinstated, not_disqualified, adequate_assurances or other. | [optional] 
**StatusDate** | Pointer to **NullableString** | The date of the status (null when the list gives none). | [optional] 
**NidpoeDate** | Pointer to **NullableString** | The date the notice of initiation of disqualification proceedings and opportunity to explain (NIDPOE) was issued. | [optional] 
**NidpoeUrl** | Pointer to **NullableString** | A link to the NIDPOE letter on the FDA website. | [optional] 
**NoohDate** | Pointer to **NullableString** | The date the notice of opportunity for hearing (NOOH) was issued. | [optional] 
**NoohUrl** | Pointer to **NullableString** | A link to the NOOH letter on the FDA website. | [optional] 
**PoReportDate** | Pointer to **NullableString** | The date of the Presiding Officer&#39;s report. | [optional] 
**PoReportUrl** | Pointer to **NullableString** | A link to the Presiding Officer&#39;s report on the FDA website. | [optional] 
**CommissionerDecisionDate** | Pointer to **NullableString** | The date of the Commissioner&#39;s decision. | [optional] 
**CommissionerDecisionUrl** | Pointer to **NullableString** | A link to the Commissioner&#39;s decision on the FDA website. | [optional] 
**InvestigatorPersonId** | Pointer to **NullableString** | The matched investigator&#39;s resolved person key, the id in the web page address (/people/&lt;id&gt;); null when the name did not reach a person. The entry key of the investigators object type. | [optional] 
**MatchTier** | Pointer to **NullableString** | How the listed investigator was matched to a person: curated, high, medium, low (a bare-name match, nothing corroborates it), ambiguous (several candidates, none chosen) or unresolved (no person record found, or a loose name candidate nothing corroborates). | [optional] 
**MatchBasis** | Pointer to **NullableString** | Why the tier holds, for example site_city or npi_city for high, name_only for low, multi_uncorroborated or name_only_geo_conflict for ambiguous, no_candidate for unresolved. | [optional] 
**SourceUrl** | Pointer to **NullableString** | A link to the FDA proceedings page. | [optional] 

## Methods

### NewFdaDisqualificationProceedingsRow

`func NewFdaDisqualificationProceedingsRow() *FdaDisqualificationProceedingsRow`

NewFdaDisqualificationProceedingsRow instantiates a new FdaDisqualificationProceedingsRow object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFdaDisqualificationProceedingsRowWithDefaults

`func NewFdaDisqualificationProceedingsRowWithDefaults() *FdaDisqualificationProceedingsRow`

NewFdaDisqualificationProceedingsRowWithDefaults instantiates a new FdaDisqualificationProceedingsRow object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDisqualificationId

`func (o *FdaDisqualificationProceedingsRow) GetDisqualificationId() string`

GetDisqualificationId returns the DisqualificationId field if non-nil, zero value otherwise.

### GetDisqualificationIdOk

`func (o *FdaDisqualificationProceedingsRow) GetDisqualificationIdOk() (*string, bool)`

GetDisqualificationIdOk returns a tuple with the DisqualificationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisqualificationId

`func (o *FdaDisqualificationProceedingsRow) SetDisqualificationId(v string)`

SetDisqualificationId sets DisqualificationId field to given value.

### HasDisqualificationId

`func (o *FdaDisqualificationProceedingsRow) HasDisqualificationId() bool`

HasDisqualificationId returns a boolean if a field has been set.

### SetDisqualificationIdNil

`func (o *FdaDisqualificationProceedingsRow) SetDisqualificationIdNil(b bool)`

 SetDisqualificationIdNil sets the value for DisqualificationId to be an explicit nil

### UnsetDisqualificationId
`func (o *FdaDisqualificationProceedingsRow) UnsetDisqualificationId()`

UnsetDisqualificationId ensures that no value is present for DisqualificationId, not even an explicit nil
### GetListedName

`func (o *FdaDisqualificationProceedingsRow) GetListedName() string`

GetListedName returns the ListedName field if non-nil, zero value otherwise.

### GetListedNameOk

`func (o *FdaDisqualificationProceedingsRow) GetListedNameOk() (*string, bool)`

GetListedNameOk returns a tuple with the ListedName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetListedName

`func (o *FdaDisqualificationProceedingsRow) SetListedName(v string)`

SetListedName sets ListedName field to given value.

### HasListedName

`func (o *FdaDisqualificationProceedingsRow) HasListedName() bool`

HasListedName returns a boolean if a field has been set.

### SetListedNameNil

`func (o *FdaDisqualificationProceedingsRow) SetListedNameNil(b bool)`

 SetListedNameNil sets the value for ListedName to be an explicit nil

### UnsetListedName
`func (o *FdaDisqualificationProceedingsRow) UnsetListedName()`

UnsetListedName ensures that no value is present for ListedName, not even an explicit nil
### GetCity

`func (o *FdaDisqualificationProceedingsRow) GetCity() string`

GetCity returns the City field if non-nil, zero value otherwise.

### GetCityOk

`func (o *FdaDisqualificationProceedingsRow) GetCityOk() (*string, bool)`

GetCityOk returns a tuple with the City field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCity

`func (o *FdaDisqualificationProceedingsRow) SetCity(v string)`

SetCity sets City field to given value.

### HasCity

`func (o *FdaDisqualificationProceedingsRow) HasCity() bool`

HasCity returns a boolean if a field has been set.

### SetCityNil

`func (o *FdaDisqualificationProceedingsRow) SetCityNil(b bool)`

 SetCityNil sets the value for City to be an explicit nil

### UnsetCity
`func (o *FdaDisqualificationProceedingsRow) UnsetCity()`

UnsetCity ensures that no value is present for City, not even an explicit nil
### GetState

`func (o *FdaDisqualificationProceedingsRow) GetState() string`

GetState returns the State field if non-nil, zero value otherwise.

### GetStateOk

`func (o *FdaDisqualificationProceedingsRow) GetStateOk() (*string, bool)`

GetStateOk returns a tuple with the State field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetState

`func (o *FdaDisqualificationProceedingsRow) SetState(v string)`

SetState sets State field to given value.

### HasState

`func (o *FdaDisqualificationProceedingsRow) HasState() bool`

HasState returns a boolean if a field has been set.

### SetStateNil

`func (o *FdaDisqualificationProceedingsRow) SetStateNil(b bool)`

 SetStateNil sets the value for State to be an explicit nil

### UnsetState
`func (o *FdaDisqualificationProceedingsRow) UnsetState()`

UnsetState ensures that no value is present for State, not even an explicit nil
### GetCenter

`func (o *FdaDisqualificationProceedingsRow) GetCenter() string`

GetCenter returns the Center field if non-nil, zero value otherwise.

### GetCenterOk

`func (o *FdaDisqualificationProceedingsRow) GetCenterOk() (*string, bool)`

GetCenterOk returns a tuple with the Center field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCenter

`func (o *FdaDisqualificationProceedingsRow) SetCenter(v string)`

SetCenter sets Center field to given value.

### HasCenter

`func (o *FdaDisqualificationProceedingsRow) HasCenter() bool`

HasCenter returns a boolean if a field has been set.

### SetCenterNil

`func (o *FdaDisqualificationProceedingsRow) SetCenterNil(b bool)`

 SetCenterNil sets the value for Center to be an explicit nil

### UnsetCenter
`func (o *FdaDisqualificationProceedingsRow) UnsetCenter()`

UnsetCenter ensures that no value is present for Center, not even an explicit nil
### GetStatus

`func (o *FdaDisqualificationProceedingsRow) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *FdaDisqualificationProceedingsRow) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *FdaDisqualificationProceedingsRow) SetStatus(v string)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *FdaDisqualificationProceedingsRow) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### SetStatusNil

`func (o *FdaDisqualificationProceedingsRow) SetStatusNil(b bool)`

 SetStatusNil sets the value for Status to be an explicit nil

### UnsetStatus
`func (o *FdaDisqualificationProceedingsRow) UnsetStatus()`

UnsetStatus ensures that no value is present for Status, not even an explicit nil
### GetStatusLabel

`func (o *FdaDisqualificationProceedingsRow) GetStatusLabel() string`

GetStatusLabel returns the StatusLabel field if non-nil, zero value otherwise.

### GetStatusLabelOk

`func (o *FdaDisqualificationProceedingsRow) GetStatusLabelOk() (*string, bool)`

GetStatusLabelOk returns a tuple with the StatusLabel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatusLabel

`func (o *FdaDisqualificationProceedingsRow) SetStatusLabel(v string)`

SetStatusLabel sets StatusLabel field to given value.

### HasStatusLabel

`func (o *FdaDisqualificationProceedingsRow) HasStatusLabel() bool`

HasStatusLabel returns a boolean if a field has been set.

### SetStatusLabelNil

`func (o *FdaDisqualificationProceedingsRow) SetStatusLabelNil(b bool)`

 SetStatusLabelNil sets the value for StatusLabel to be an explicit nil

### UnsetStatusLabel
`func (o *FdaDisqualificationProceedingsRow) UnsetStatusLabel()`

UnsetStatusLabel ensures that no value is present for StatusLabel, not even an explicit nil
### GetStatusGroup

`func (o *FdaDisqualificationProceedingsRow) GetStatusGroup() string`

GetStatusGroup returns the StatusGroup field if non-nil, zero value otherwise.

### GetStatusGroupOk

`func (o *FdaDisqualificationProceedingsRow) GetStatusGroupOk() (*string, bool)`

GetStatusGroupOk returns a tuple with the StatusGroup field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatusGroup

`func (o *FdaDisqualificationProceedingsRow) SetStatusGroup(v string)`

SetStatusGroup sets StatusGroup field to given value.

### HasStatusGroup

`func (o *FdaDisqualificationProceedingsRow) HasStatusGroup() bool`

HasStatusGroup returns a boolean if a field has been set.

### SetStatusGroupNil

`func (o *FdaDisqualificationProceedingsRow) SetStatusGroupNil(b bool)`

 SetStatusGroupNil sets the value for StatusGroup to be an explicit nil

### UnsetStatusGroup
`func (o *FdaDisqualificationProceedingsRow) UnsetStatusGroup()`

UnsetStatusGroup ensures that no value is present for StatusGroup, not even an explicit nil
### GetStatusDate

`func (o *FdaDisqualificationProceedingsRow) GetStatusDate() string`

GetStatusDate returns the StatusDate field if non-nil, zero value otherwise.

### GetStatusDateOk

`func (o *FdaDisqualificationProceedingsRow) GetStatusDateOk() (*string, bool)`

GetStatusDateOk returns a tuple with the StatusDate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatusDate

`func (o *FdaDisqualificationProceedingsRow) SetStatusDate(v string)`

SetStatusDate sets StatusDate field to given value.

### HasStatusDate

`func (o *FdaDisqualificationProceedingsRow) HasStatusDate() bool`

HasStatusDate returns a boolean if a field has been set.

### SetStatusDateNil

`func (o *FdaDisqualificationProceedingsRow) SetStatusDateNil(b bool)`

 SetStatusDateNil sets the value for StatusDate to be an explicit nil

### UnsetStatusDate
`func (o *FdaDisqualificationProceedingsRow) UnsetStatusDate()`

UnsetStatusDate ensures that no value is present for StatusDate, not even an explicit nil
### GetNidpoeDate

`func (o *FdaDisqualificationProceedingsRow) GetNidpoeDate() string`

GetNidpoeDate returns the NidpoeDate field if non-nil, zero value otherwise.

### GetNidpoeDateOk

`func (o *FdaDisqualificationProceedingsRow) GetNidpoeDateOk() (*string, bool)`

GetNidpoeDateOk returns a tuple with the NidpoeDate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNidpoeDate

`func (o *FdaDisqualificationProceedingsRow) SetNidpoeDate(v string)`

SetNidpoeDate sets NidpoeDate field to given value.

### HasNidpoeDate

`func (o *FdaDisqualificationProceedingsRow) HasNidpoeDate() bool`

HasNidpoeDate returns a boolean if a field has been set.

### SetNidpoeDateNil

`func (o *FdaDisqualificationProceedingsRow) SetNidpoeDateNil(b bool)`

 SetNidpoeDateNil sets the value for NidpoeDate to be an explicit nil

### UnsetNidpoeDate
`func (o *FdaDisqualificationProceedingsRow) UnsetNidpoeDate()`

UnsetNidpoeDate ensures that no value is present for NidpoeDate, not even an explicit nil
### GetNidpoeUrl

`func (o *FdaDisqualificationProceedingsRow) GetNidpoeUrl() string`

GetNidpoeUrl returns the NidpoeUrl field if non-nil, zero value otherwise.

### GetNidpoeUrlOk

`func (o *FdaDisqualificationProceedingsRow) GetNidpoeUrlOk() (*string, bool)`

GetNidpoeUrlOk returns a tuple with the NidpoeUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNidpoeUrl

`func (o *FdaDisqualificationProceedingsRow) SetNidpoeUrl(v string)`

SetNidpoeUrl sets NidpoeUrl field to given value.

### HasNidpoeUrl

`func (o *FdaDisqualificationProceedingsRow) HasNidpoeUrl() bool`

HasNidpoeUrl returns a boolean if a field has been set.

### SetNidpoeUrlNil

`func (o *FdaDisqualificationProceedingsRow) SetNidpoeUrlNil(b bool)`

 SetNidpoeUrlNil sets the value for NidpoeUrl to be an explicit nil

### UnsetNidpoeUrl
`func (o *FdaDisqualificationProceedingsRow) UnsetNidpoeUrl()`

UnsetNidpoeUrl ensures that no value is present for NidpoeUrl, not even an explicit nil
### GetNoohDate

`func (o *FdaDisqualificationProceedingsRow) GetNoohDate() string`

GetNoohDate returns the NoohDate field if non-nil, zero value otherwise.

### GetNoohDateOk

`func (o *FdaDisqualificationProceedingsRow) GetNoohDateOk() (*string, bool)`

GetNoohDateOk returns a tuple with the NoohDate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNoohDate

`func (o *FdaDisqualificationProceedingsRow) SetNoohDate(v string)`

SetNoohDate sets NoohDate field to given value.

### HasNoohDate

`func (o *FdaDisqualificationProceedingsRow) HasNoohDate() bool`

HasNoohDate returns a boolean if a field has been set.

### SetNoohDateNil

`func (o *FdaDisqualificationProceedingsRow) SetNoohDateNil(b bool)`

 SetNoohDateNil sets the value for NoohDate to be an explicit nil

### UnsetNoohDate
`func (o *FdaDisqualificationProceedingsRow) UnsetNoohDate()`

UnsetNoohDate ensures that no value is present for NoohDate, not even an explicit nil
### GetNoohUrl

`func (o *FdaDisqualificationProceedingsRow) GetNoohUrl() string`

GetNoohUrl returns the NoohUrl field if non-nil, zero value otherwise.

### GetNoohUrlOk

`func (o *FdaDisqualificationProceedingsRow) GetNoohUrlOk() (*string, bool)`

GetNoohUrlOk returns a tuple with the NoohUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNoohUrl

`func (o *FdaDisqualificationProceedingsRow) SetNoohUrl(v string)`

SetNoohUrl sets NoohUrl field to given value.

### HasNoohUrl

`func (o *FdaDisqualificationProceedingsRow) HasNoohUrl() bool`

HasNoohUrl returns a boolean if a field has been set.

### SetNoohUrlNil

`func (o *FdaDisqualificationProceedingsRow) SetNoohUrlNil(b bool)`

 SetNoohUrlNil sets the value for NoohUrl to be an explicit nil

### UnsetNoohUrl
`func (o *FdaDisqualificationProceedingsRow) UnsetNoohUrl()`

UnsetNoohUrl ensures that no value is present for NoohUrl, not even an explicit nil
### GetPoReportDate

`func (o *FdaDisqualificationProceedingsRow) GetPoReportDate() string`

GetPoReportDate returns the PoReportDate field if non-nil, zero value otherwise.

### GetPoReportDateOk

`func (o *FdaDisqualificationProceedingsRow) GetPoReportDateOk() (*string, bool)`

GetPoReportDateOk returns a tuple with the PoReportDate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPoReportDate

`func (o *FdaDisqualificationProceedingsRow) SetPoReportDate(v string)`

SetPoReportDate sets PoReportDate field to given value.

### HasPoReportDate

`func (o *FdaDisqualificationProceedingsRow) HasPoReportDate() bool`

HasPoReportDate returns a boolean if a field has been set.

### SetPoReportDateNil

`func (o *FdaDisqualificationProceedingsRow) SetPoReportDateNil(b bool)`

 SetPoReportDateNil sets the value for PoReportDate to be an explicit nil

### UnsetPoReportDate
`func (o *FdaDisqualificationProceedingsRow) UnsetPoReportDate()`

UnsetPoReportDate ensures that no value is present for PoReportDate, not even an explicit nil
### GetPoReportUrl

`func (o *FdaDisqualificationProceedingsRow) GetPoReportUrl() string`

GetPoReportUrl returns the PoReportUrl field if non-nil, zero value otherwise.

### GetPoReportUrlOk

`func (o *FdaDisqualificationProceedingsRow) GetPoReportUrlOk() (*string, bool)`

GetPoReportUrlOk returns a tuple with the PoReportUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPoReportUrl

`func (o *FdaDisqualificationProceedingsRow) SetPoReportUrl(v string)`

SetPoReportUrl sets PoReportUrl field to given value.

### HasPoReportUrl

`func (o *FdaDisqualificationProceedingsRow) HasPoReportUrl() bool`

HasPoReportUrl returns a boolean if a field has been set.

### SetPoReportUrlNil

`func (o *FdaDisqualificationProceedingsRow) SetPoReportUrlNil(b bool)`

 SetPoReportUrlNil sets the value for PoReportUrl to be an explicit nil

### UnsetPoReportUrl
`func (o *FdaDisqualificationProceedingsRow) UnsetPoReportUrl()`

UnsetPoReportUrl ensures that no value is present for PoReportUrl, not even an explicit nil
### GetCommissionerDecisionDate

`func (o *FdaDisqualificationProceedingsRow) GetCommissionerDecisionDate() string`

GetCommissionerDecisionDate returns the CommissionerDecisionDate field if non-nil, zero value otherwise.

### GetCommissionerDecisionDateOk

`func (o *FdaDisqualificationProceedingsRow) GetCommissionerDecisionDateOk() (*string, bool)`

GetCommissionerDecisionDateOk returns a tuple with the CommissionerDecisionDate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCommissionerDecisionDate

`func (o *FdaDisqualificationProceedingsRow) SetCommissionerDecisionDate(v string)`

SetCommissionerDecisionDate sets CommissionerDecisionDate field to given value.

### HasCommissionerDecisionDate

`func (o *FdaDisqualificationProceedingsRow) HasCommissionerDecisionDate() bool`

HasCommissionerDecisionDate returns a boolean if a field has been set.

### SetCommissionerDecisionDateNil

`func (o *FdaDisqualificationProceedingsRow) SetCommissionerDecisionDateNil(b bool)`

 SetCommissionerDecisionDateNil sets the value for CommissionerDecisionDate to be an explicit nil

### UnsetCommissionerDecisionDate
`func (o *FdaDisqualificationProceedingsRow) UnsetCommissionerDecisionDate()`

UnsetCommissionerDecisionDate ensures that no value is present for CommissionerDecisionDate, not even an explicit nil
### GetCommissionerDecisionUrl

`func (o *FdaDisqualificationProceedingsRow) GetCommissionerDecisionUrl() string`

GetCommissionerDecisionUrl returns the CommissionerDecisionUrl field if non-nil, zero value otherwise.

### GetCommissionerDecisionUrlOk

`func (o *FdaDisqualificationProceedingsRow) GetCommissionerDecisionUrlOk() (*string, bool)`

GetCommissionerDecisionUrlOk returns a tuple with the CommissionerDecisionUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCommissionerDecisionUrl

`func (o *FdaDisqualificationProceedingsRow) SetCommissionerDecisionUrl(v string)`

SetCommissionerDecisionUrl sets CommissionerDecisionUrl field to given value.

### HasCommissionerDecisionUrl

`func (o *FdaDisqualificationProceedingsRow) HasCommissionerDecisionUrl() bool`

HasCommissionerDecisionUrl returns a boolean if a field has been set.

### SetCommissionerDecisionUrlNil

`func (o *FdaDisqualificationProceedingsRow) SetCommissionerDecisionUrlNil(b bool)`

 SetCommissionerDecisionUrlNil sets the value for CommissionerDecisionUrl to be an explicit nil

### UnsetCommissionerDecisionUrl
`func (o *FdaDisqualificationProceedingsRow) UnsetCommissionerDecisionUrl()`

UnsetCommissionerDecisionUrl ensures that no value is present for CommissionerDecisionUrl, not even an explicit nil
### GetInvestigatorPersonId

`func (o *FdaDisqualificationProceedingsRow) GetInvestigatorPersonId() string`

GetInvestigatorPersonId returns the InvestigatorPersonId field if non-nil, zero value otherwise.

### GetInvestigatorPersonIdOk

`func (o *FdaDisqualificationProceedingsRow) GetInvestigatorPersonIdOk() (*string, bool)`

GetInvestigatorPersonIdOk returns a tuple with the InvestigatorPersonId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInvestigatorPersonId

`func (o *FdaDisqualificationProceedingsRow) SetInvestigatorPersonId(v string)`

SetInvestigatorPersonId sets InvestigatorPersonId field to given value.

### HasInvestigatorPersonId

`func (o *FdaDisqualificationProceedingsRow) HasInvestigatorPersonId() bool`

HasInvestigatorPersonId returns a boolean if a field has been set.

### SetInvestigatorPersonIdNil

`func (o *FdaDisqualificationProceedingsRow) SetInvestigatorPersonIdNil(b bool)`

 SetInvestigatorPersonIdNil sets the value for InvestigatorPersonId to be an explicit nil

### UnsetInvestigatorPersonId
`func (o *FdaDisqualificationProceedingsRow) UnsetInvestigatorPersonId()`

UnsetInvestigatorPersonId ensures that no value is present for InvestigatorPersonId, not even an explicit nil
### GetMatchTier

`func (o *FdaDisqualificationProceedingsRow) GetMatchTier() string`

GetMatchTier returns the MatchTier field if non-nil, zero value otherwise.

### GetMatchTierOk

`func (o *FdaDisqualificationProceedingsRow) GetMatchTierOk() (*string, bool)`

GetMatchTierOk returns a tuple with the MatchTier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMatchTier

`func (o *FdaDisqualificationProceedingsRow) SetMatchTier(v string)`

SetMatchTier sets MatchTier field to given value.

### HasMatchTier

`func (o *FdaDisqualificationProceedingsRow) HasMatchTier() bool`

HasMatchTier returns a boolean if a field has been set.

### SetMatchTierNil

`func (o *FdaDisqualificationProceedingsRow) SetMatchTierNil(b bool)`

 SetMatchTierNil sets the value for MatchTier to be an explicit nil

### UnsetMatchTier
`func (o *FdaDisqualificationProceedingsRow) UnsetMatchTier()`

UnsetMatchTier ensures that no value is present for MatchTier, not even an explicit nil
### GetMatchBasis

`func (o *FdaDisqualificationProceedingsRow) GetMatchBasis() string`

GetMatchBasis returns the MatchBasis field if non-nil, zero value otherwise.

### GetMatchBasisOk

`func (o *FdaDisqualificationProceedingsRow) GetMatchBasisOk() (*string, bool)`

GetMatchBasisOk returns a tuple with the MatchBasis field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMatchBasis

`func (o *FdaDisqualificationProceedingsRow) SetMatchBasis(v string)`

SetMatchBasis sets MatchBasis field to given value.

### HasMatchBasis

`func (o *FdaDisqualificationProceedingsRow) HasMatchBasis() bool`

HasMatchBasis returns a boolean if a field has been set.

### SetMatchBasisNil

`func (o *FdaDisqualificationProceedingsRow) SetMatchBasisNil(b bool)`

 SetMatchBasisNil sets the value for MatchBasis to be an explicit nil

### UnsetMatchBasis
`func (o *FdaDisqualificationProceedingsRow) UnsetMatchBasis()`

UnsetMatchBasis ensures that no value is present for MatchBasis, not even an explicit nil
### GetSourceUrl

`func (o *FdaDisqualificationProceedingsRow) GetSourceUrl() string`

GetSourceUrl returns the SourceUrl field if non-nil, zero value otherwise.

### GetSourceUrlOk

`func (o *FdaDisqualificationProceedingsRow) GetSourceUrlOk() (*string, bool)`

GetSourceUrlOk returns a tuple with the SourceUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceUrl

`func (o *FdaDisqualificationProceedingsRow) SetSourceUrl(v string)`

SetSourceUrl sets SourceUrl field to given value.

### HasSourceUrl

`func (o *FdaDisqualificationProceedingsRow) HasSourceUrl() bool`

HasSourceUrl returns a boolean if a field has been set.

### SetSourceUrlNil

`func (o *FdaDisqualificationProceedingsRow) SetSourceUrlNil(b bool)`

 SetSourceUrlNil sets the value for SourceUrl to be an explicit nil

### UnsetSourceUrl
`func (o *FdaDisqualificationProceedingsRow) UnsetSourceUrl()`

UnsetSourceUrl ensures that no value is present for SourceUrl, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



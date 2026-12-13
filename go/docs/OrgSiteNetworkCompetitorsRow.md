# OrgSiteNetworkCompetitorsRow

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CompetitorKind** | Pointer to **NullableString** | The competitor kind of the row; always site_network here. The drug-program kind lives in company_competitors. | [optional] 
**OrgId** | Pointer to **NullableString** | Legal-entity level: the site network the row is about (edgar:..., ror:... or sponsor:...), the entry key for the legal_entities object type. | [optional] 
**OrgName** | Pointer to **NullableString** | Display name of the site network. | [optional] 
**CompetitorOrgId** | Pointer to **NullableString** | Legal-entity level: the competing site network. | [optional] 
**CompetitorName** | Pointer to **NullableString** | Display name of the competing site network. | [optional] 
**CompetitorRank** | Pointer to **NullableInt32** | The competitor&#39;s rank among the site network&#39;s competitors, from 1, by score then shared lead sponsors. | [optional] 
**CompetitorScore** | Pointer to **NullableFloat32** | site_network_v1 score, 0 to 100, denominated on org_id: 100 times the weighted sum of sponsor_share (0.5), geo_share (0.25) and condition_share (0.25). | [optional] 
**NCandidates** | Pointer to **NullableInt32** | Judged site networks with a shared lead sponsor for this org_id, before the top-25 cut. | [optional] 
**SponsorShare** | Pointer to **NullableFloat32** | The share of org_id&#39;s trials since window_start_year, among those with a lead sponsor, whose lead sponsor the competitor also hosted a trial for (0 to 1). | [optional] 
**GeoShare** | Pointer to **NullableFloat32** | The share of org_id&#39;s locations in a region (a US state, or a country outside the US) where the competitor also has a location (0 to 1). | [optional] 
**ConditionShare** | Pointer to **NullableFloat32** | The share of org_id&#39;s trial and MeSH condition term pairs since window_start_year whose term the competitor also has in the window (0 to 1). | [optional] 
**NSharedSponsors** | Pointer to **NullableInt32** | Distinct lead sponsors, rolled to their consolidated organization, that both hosted a trial for since window_start_year. | [optional] 
**NSharedUsStates** | Pointer to **NullableInt32** | US states where both have a location. | [optional] 
**NSharedCountries** | Pointer to **NullableInt32** | Countries where both have a location, the US included. | [optional] 
**NSharedConditions** | Pointer to **NullableInt32** | Distinct MeSH condition terms both have on trials since window_start_year. | [optional] 
**TopSharedSponsors** | Pointer to **[]string** | Up to five shared lead sponsors, by the number of org_id&#39;s trials they led, then name. | [optional] 
**TopSharedRegions** | Pointer to **[]string** | Up to five shared regions (US states and countries), by org_id&#39;s locations in them, then name. | [optional] 
**TopSharedConditions** | Pointer to **[]string** | Up to five shared MeSH condition terms, by the number of org_id&#39;s trials carrying them, then name. | [optional] 
**CompetitorNSiteRecords** | Pointer to **NullableInt64** | Site records linked to the competitor, as its organization page shows. | [optional] 
**CompetitorNPlaces** | Pointer to **NullableInt64** | Distinct locations (city, state, country) of the competitor, the figure its organization page labels locations. | [optional] 
**CompetitorNHostedTrials** | Pointer to **NullableInt64** | Trials the competitor hosts at its sites, all years. | [optional] 
**CompetitorNRecentTrials** | Pointer to **NullableInt32** | Of those, trials that started since window_start_year. | [optional] 
**CompetitorLastStartYear** | Pointer to **NullableInt32** | The latest start year among the competitor&#39;s hosted trials; null when none is dated. | [optional] 
**NSubjectRecentTrials** | Pointer to **NullableInt32** | The denominator behind sponsor_share and condition_share: org_id&#39;s hosted trials that started since window_start_year. | [optional] 
**NSubjectRegions** | Pointer to **NullableInt32** | The regions org_id has locations in (the denominator behind geo_share counts places, not regions; this is the distinct region count). | [optional] 
**WindowStartYear** | Pointer to **NullableInt32** | The first trial start year inside the window (the build year minus five). | [optional] 
**MethodVersion** | Pointer to **NullableString** | The score method; changes whenever the formula does. | [optional] 

## Methods

### NewOrgSiteNetworkCompetitorsRow

`func NewOrgSiteNetworkCompetitorsRow() *OrgSiteNetworkCompetitorsRow`

NewOrgSiteNetworkCompetitorsRow instantiates a new OrgSiteNetworkCompetitorsRow object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewOrgSiteNetworkCompetitorsRowWithDefaults

`func NewOrgSiteNetworkCompetitorsRowWithDefaults() *OrgSiteNetworkCompetitorsRow`

NewOrgSiteNetworkCompetitorsRowWithDefaults instantiates a new OrgSiteNetworkCompetitorsRow object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCompetitorKind

`func (o *OrgSiteNetworkCompetitorsRow) GetCompetitorKind() string`

GetCompetitorKind returns the CompetitorKind field if non-nil, zero value otherwise.

### GetCompetitorKindOk

`func (o *OrgSiteNetworkCompetitorsRow) GetCompetitorKindOk() (*string, bool)`

GetCompetitorKindOk returns a tuple with the CompetitorKind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCompetitorKind

`func (o *OrgSiteNetworkCompetitorsRow) SetCompetitorKind(v string)`

SetCompetitorKind sets CompetitorKind field to given value.

### HasCompetitorKind

`func (o *OrgSiteNetworkCompetitorsRow) HasCompetitorKind() bool`

HasCompetitorKind returns a boolean if a field has been set.

### SetCompetitorKindNil

`func (o *OrgSiteNetworkCompetitorsRow) SetCompetitorKindNil(b bool)`

 SetCompetitorKindNil sets the value for CompetitorKind to be an explicit nil

### UnsetCompetitorKind
`func (o *OrgSiteNetworkCompetitorsRow) UnsetCompetitorKind()`

UnsetCompetitorKind ensures that no value is present for CompetitorKind, not even an explicit nil
### GetOrgId

`func (o *OrgSiteNetworkCompetitorsRow) GetOrgId() string`

GetOrgId returns the OrgId field if non-nil, zero value otherwise.

### GetOrgIdOk

`func (o *OrgSiteNetworkCompetitorsRow) GetOrgIdOk() (*string, bool)`

GetOrgIdOk returns a tuple with the OrgId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrgId

`func (o *OrgSiteNetworkCompetitorsRow) SetOrgId(v string)`

SetOrgId sets OrgId field to given value.

### HasOrgId

`func (o *OrgSiteNetworkCompetitorsRow) HasOrgId() bool`

HasOrgId returns a boolean if a field has been set.

### SetOrgIdNil

`func (o *OrgSiteNetworkCompetitorsRow) SetOrgIdNil(b bool)`

 SetOrgIdNil sets the value for OrgId to be an explicit nil

### UnsetOrgId
`func (o *OrgSiteNetworkCompetitorsRow) UnsetOrgId()`

UnsetOrgId ensures that no value is present for OrgId, not even an explicit nil
### GetOrgName

`func (o *OrgSiteNetworkCompetitorsRow) GetOrgName() string`

GetOrgName returns the OrgName field if non-nil, zero value otherwise.

### GetOrgNameOk

`func (o *OrgSiteNetworkCompetitorsRow) GetOrgNameOk() (*string, bool)`

GetOrgNameOk returns a tuple with the OrgName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrgName

`func (o *OrgSiteNetworkCompetitorsRow) SetOrgName(v string)`

SetOrgName sets OrgName field to given value.

### HasOrgName

`func (o *OrgSiteNetworkCompetitorsRow) HasOrgName() bool`

HasOrgName returns a boolean if a field has been set.

### SetOrgNameNil

`func (o *OrgSiteNetworkCompetitorsRow) SetOrgNameNil(b bool)`

 SetOrgNameNil sets the value for OrgName to be an explicit nil

### UnsetOrgName
`func (o *OrgSiteNetworkCompetitorsRow) UnsetOrgName()`

UnsetOrgName ensures that no value is present for OrgName, not even an explicit nil
### GetCompetitorOrgId

`func (o *OrgSiteNetworkCompetitorsRow) GetCompetitorOrgId() string`

GetCompetitorOrgId returns the CompetitorOrgId field if non-nil, zero value otherwise.

### GetCompetitorOrgIdOk

`func (o *OrgSiteNetworkCompetitorsRow) GetCompetitorOrgIdOk() (*string, bool)`

GetCompetitorOrgIdOk returns a tuple with the CompetitorOrgId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCompetitorOrgId

`func (o *OrgSiteNetworkCompetitorsRow) SetCompetitorOrgId(v string)`

SetCompetitorOrgId sets CompetitorOrgId field to given value.

### HasCompetitorOrgId

`func (o *OrgSiteNetworkCompetitorsRow) HasCompetitorOrgId() bool`

HasCompetitorOrgId returns a boolean if a field has been set.

### SetCompetitorOrgIdNil

`func (o *OrgSiteNetworkCompetitorsRow) SetCompetitorOrgIdNil(b bool)`

 SetCompetitorOrgIdNil sets the value for CompetitorOrgId to be an explicit nil

### UnsetCompetitorOrgId
`func (o *OrgSiteNetworkCompetitorsRow) UnsetCompetitorOrgId()`

UnsetCompetitorOrgId ensures that no value is present for CompetitorOrgId, not even an explicit nil
### GetCompetitorName

`func (o *OrgSiteNetworkCompetitorsRow) GetCompetitorName() string`

GetCompetitorName returns the CompetitorName field if non-nil, zero value otherwise.

### GetCompetitorNameOk

`func (o *OrgSiteNetworkCompetitorsRow) GetCompetitorNameOk() (*string, bool)`

GetCompetitorNameOk returns a tuple with the CompetitorName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCompetitorName

`func (o *OrgSiteNetworkCompetitorsRow) SetCompetitorName(v string)`

SetCompetitorName sets CompetitorName field to given value.

### HasCompetitorName

`func (o *OrgSiteNetworkCompetitorsRow) HasCompetitorName() bool`

HasCompetitorName returns a boolean if a field has been set.

### SetCompetitorNameNil

`func (o *OrgSiteNetworkCompetitorsRow) SetCompetitorNameNil(b bool)`

 SetCompetitorNameNil sets the value for CompetitorName to be an explicit nil

### UnsetCompetitorName
`func (o *OrgSiteNetworkCompetitorsRow) UnsetCompetitorName()`

UnsetCompetitorName ensures that no value is present for CompetitorName, not even an explicit nil
### GetCompetitorRank

`func (o *OrgSiteNetworkCompetitorsRow) GetCompetitorRank() int32`

GetCompetitorRank returns the CompetitorRank field if non-nil, zero value otherwise.

### GetCompetitorRankOk

`func (o *OrgSiteNetworkCompetitorsRow) GetCompetitorRankOk() (*int32, bool)`

GetCompetitorRankOk returns a tuple with the CompetitorRank field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCompetitorRank

`func (o *OrgSiteNetworkCompetitorsRow) SetCompetitorRank(v int32)`

SetCompetitorRank sets CompetitorRank field to given value.

### HasCompetitorRank

`func (o *OrgSiteNetworkCompetitorsRow) HasCompetitorRank() bool`

HasCompetitorRank returns a boolean if a field has been set.

### SetCompetitorRankNil

`func (o *OrgSiteNetworkCompetitorsRow) SetCompetitorRankNil(b bool)`

 SetCompetitorRankNil sets the value for CompetitorRank to be an explicit nil

### UnsetCompetitorRank
`func (o *OrgSiteNetworkCompetitorsRow) UnsetCompetitorRank()`

UnsetCompetitorRank ensures that no value is present for CompetitorRank, not even an explicit nil
### GetCompetitorScore

`func (o *OrgSiteNetworkCompetitorsRow) GetCompetitorScore() float32`

GetCompetitorScore returns the CompetitorScore field if non-nil, zero value otherwise.

### GetCompetitorScoreOk

`func (o *OrgSiteNetworkCompetitorsRow) GetCompetitorScoreOk() (*float32, bool)`

GetCompetitorScoreOk returns a tuple with the CompetitorScore field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCompetitorScore

`func (o *OrgSiteNetworkCompetitorsRow) SetCompetitorScore(v float32)`

SetCompetitorScore sets CompetitorScore field to given value.

### HasCompetitorScore

`func (o *OrgSiteNetworkCompetitorsRow) HasCompetitorScore() bool`

HasCompetitorScore returns a boolean if a field has been set.

### SetCompetitorScoreNil

`func (o *OrgSiteNetworkCompetitorsRow) SetCompetitorScoreNil(b bool)`

 SetCompetitorScoreNil sets the value for CompetitorScore to be an explicit nil

### UnsetCompetitorScore
`func (o *OrgSiteNetworkCompetitorsRow) UnsetCompetitorScore()`

UnsetCompetitorScore ensures that no value is present for CompetitorScore, not even an explicit nil
### GetNCandidates

`func (o *OrgSiteNetworkCompetitorsRow) GetNCandidates() int32`

GetNCandidates returns the NCandidates field if non-nil, zero value otherwise.

### GetNCandidatesOk

`func (o *OrgSiteNetworkCompetitorsRow) GetNCandidatesOk() (*int32, bool)`

GetNCandidatesOk returns a tuple with the NCandidates field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNCandidates

`func (o *OrgSiteNetworkCompetitorsRow) SetNCandidates(v int32)`

SetNCandidates sets NCandidates field to given value.

### HasNCandidates

`func (o *OrgSiteNetworkCompetitorsRow) HasNCandidates() bool`

HasNCandidates returns a boolean if a field has been set.

### SetNCandidatesNil

`func (o *OrgSiteNetworkCompetitorsRow) SetNCandidatesNil(b bool)`

 SetNCandidatesNil sets the value for NCandidates to be an explicit nil

### UnsetNCandidates
`func (o *OrgSiteNetworkCompetitorsRow) UnsetNCandidates()`

UnsetNCandidates ensures that no value is present for NCandidates, not even an explicit nil
### GetSponsorShare

`func (o *OrgSiteNetworkCompetitorsRow) GetSponsorShare() float32`

GetSponsorShare returns the SponsorShare field if non-nil, zero value otherwise.

### GetSponsorShareOk

`func (o *OrgSiteNetworkCompetitorsRow) GetSponsorShareOk() (*float32, bool)`

GetSponsorShareOk returns a tuple with the SponsorShare field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSponsorShare

`func (o *OrgSiteNetworkCompetitorsRow) SetSponsorShare(v float32)`

SetSponsorShare sets SponsorShare field to given value.

### HasSponsorShare

`func (o *OrgSiteNetworkCompetitorsRow) HasSponsorShare() bool`

HasSponsorShare returns a boolean if a field has been set.

### SetSponsorShareNil

`func (o *OrgSiteNetworkCompetitorsRow) SetSponsorShareNil(b bool)`

 SetSponsorShareNil sets the value for SponsorShare to be an explicit nil

### UnsetSponsorShare
`func (o *OrgSiteNetworkCompetitorsRow) UnsetSponsorShare()`

UnsetSponsorShare ensures that no value is present for SponsorShare, not even an explicit nil
### GetGeoShare

`func (o *OrgSiteNetworkCompetitorsRow) GetGeoShare() float32`

GetGeoShare returns the GeoShare field if non-nil, zero value otherwise.

### GetGeoShareOk

`func (o *OrgSiteNetworkCompetitorsRow) GetGeoShareOk() (*float32, bool)`

GetGeoShareOk returns a tuple with the GeoShare field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGeoShare

`func (o *OrgSiteNetworkCompetitorsRow) SetGeoShare(v float32)`

SetGeoShare sets GeoShare field to given value.

### HasGeoShare

`func (o *OrgSiteNetworkCompetitorsRow) HasGeoShare() bool`

HasGeoShare returns a boolean if a field has been set.

### SetGeoShareNil

`func (o *OrgSiteNetworkCompetitorsRow) SetGeoShareNil(b bool)`

 SetGeoShareNil sets the value for GeoShare to be an explicit nil

### UnsetGeoShare
`func (o *OrgSiteNetworkCompetitorsRow) UnsetGeoShare()`

UnsetGeoShare ensures that no value is present for GeoShare, not even an explicit nil
### GetConditionShare

`func (o *OrgSiteNetworkCompetitorsRow) GetConditionShare() float32`

GetConditionShare returns the ConditionShare field if non-nil, zero value otherwise.

### GetConditionShareOk

`func (o *OrgSiteNetworkCompetitorsRow) GetConditionShareOk() (*float32, bool)`

GetConditionShareOk returns a tuple with the ConditionShare field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConditionShare

`func (o *OrgSiteNetworkCompetitorsRow) SetConditionShare(v float32)`

SetConditionShare sets ConditionShare field to given value.

### HasConditionShare

`func (o *OrgSiteNetworkCompetitorsRow) HasConditionShare() bool`

HasConditionShare returns a boolean if a field has been set.

### SetConditionShareNil

`func (o *OrgSiteNetworkCompetitorsRow) SetConditionShareNil(b bool)`

 SetConditionShareNil sets the value for ConditionShare to be an explicit nil

### UnsetConditionShare
`func (o *OrgSiteNetworkCompetitorsRow) UnsetConditionShare()`

UnsetConditionShare ensures that no value is present for ConditionShare, not even an explicit nil
### GetNSharedSponsors

`func (o *OrgSiteNetworkCompetitorsRow) GetNSharedSponsors() int32`

GetNSharedSponsors returns the NSharedSponsors field if non-nil, zero value otherwise.

### GetNSharedSponsorsOk

`func (o *OrgSiteNetworkCompetitorsRow) GetNSharedSponsorsOk() (*int32, bool)`

GetNSharedSponsorsOk returns a tuple with the NSharedSponsors field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNSharedSponsors

`func (o *OrgSiteNetworkCompetitorsRow) SetNSharedSponsors(v int32)`

SetNSharedSponsors sets NSharedSponsors field to given value.

### HasNSharedSponsors

`func (o *OrgSiteNetworkCompetitorsRow) HasNSharedSponsors() bool`

HasNSharedSponsors returns a boolean if a field has been set.

### SetNSharedSponsorsNil

`func (o *OrgSiteNetworkCompetitorsRow) SetNSharedSponsorsNil(b bool)`

 SetNSharedSponsorsNil sets the value for NSharedSponsors to be an explicit nil

### UnsetNSharedSponsors
`func (o *OrgSiteNetworkCompetitorsRow) UnsetNSharedSponsors()`

UnsetNSharedSponsors ensures that no value is present for NSharedSponsors, not even an explicit nil
### GetNSharedUsStates

`func (o *OrgSiteNetworkCompetitorsRow) GetNSharedUsStates() int32`

GetNSharedUsStates returns the NSharedUsStates field if non-nil, zero value otherwise.

### GetNSharedUsStatesOk

`func (o *OrgSiteNetworkCompetitorsRow) GetNSharedUsStatesOk() (*int32, bool)`

GetNSharedUsStatesOk returns a tuple with the NSharedUsStates field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNSharedUsStates

`func (o *OrgSiteNetworkCompetitorsRow) SetNSharedUsStates(v int32)`

SetNSharedUsStates sets NSharedUsStates field to given value.

### HasNSharedUsStates

`func (o *OrgSiteNetworkCompetitorsRow) HasNSharedUsStates() bool`

HasNSharedUsStates returns a boolean if a field has been set.

### SetNSharedUsStatesNil

`func (o *OrgSiteNetworkCompetitorsRow) SetNSharedUsStatesNil(b bool)`

 SetNSharedUsStatesNil sets the value for NSharedUsStates to be an explicit nil

### UnsetNSharedUsStates
`func (o *OrgSiteNetworkCompetitorsRow) UnsetNSharedUsStates()`

UnsetNSharedUsStates ensures that no value is present for NSharedUsStates, not even an explicit nil
### GetNSharedCountries

`func (o *OrgSiteNetworkCompetitorsRow) GetNSharedCountries() int32`

GetNSharedCountries returns the NSharedCountries field if non-nil, zero value otherwise.

### GetNSharedCountriesOk

`func (o *OrgSiteNetworkCompetitorsRow) GetNSharedCountriesOk() (*int32, bool)`

GetNSharedCountriesOk returns a tuple with the NSharedCountries field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNSharedCountries

`func (o *OrgSiteNetworkCompetitorsRow) SetNSharedCountries(v int32)`

SetNSharedCountries sets NSharedCountries field to given value.

### HasNSharedCountries

`func (o *OrgSiteNetworkCompetitorsRow) HasNSharedCountries() bool`

HasNSharedCountries returns a boolean if a field has been set.

### SetNSharedCountriesNil

`func (o *OrgSiteNetworkCompetitorsRow) SetNSharedCountriesNil(b bool)`

 SetNSharedCountriesNil sets the value for NSharedCountries to be an explicit nil

### UnsetNSharedCountries
`func (o *OrgSiteNetworkCompetitorsRow) UnsetNSharedCountries()`

UnsetNSharedCountries ensures that no value is present for NSharedCountries, not even an explicit nil
### GetNSharedConditions

`func (o *OrgSiteNetworkCompetitorsRow) GetNSharedConditions() int32`

GetNSharedConditions returns the NSharedConditions field if non-nil, zero value otherwise.

### GetNSharedConditionsOk

`func (o *OrgSiteNetworkCompetitorsRow) GetNSharedConditionsOk() (*int32, bool)`

GetNSharedConditionsOk returns a tuple with the NSharedConditions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNSharedConditions

`func (o *OrgSiteNetworkCompetitorsRow) SetNSharedConditions(v int32)`

SetNSharedConditions sets NSharedConditions field to given value.

### HasNSharedConditions

`func (o *OrgSiteNetworkCompetitorsRow) HasNSharedConditions() bool`

HasNSharedConditions returns a boolean if a field has been set.

### SetNSharedConditionsNil

`func (o *OrgSiteNetworkCompetitorsRow) SetNSharedConditionsNil(b bool)`

 SetNSharedConditionsNil sets the value for NSharedConditions to be an explicit nil

### UnsetNSharedConditions
`func (o *OrgSiteNetworkCompetitorsRow) UnsetNSharedConditions()`

UnsetNSharedConditions ensures that no value is present for NSharedConditions, not even an explicit nil
### GetTopSharedSponsors

`func (o *OrgSiteNetworkCompetitorsRow) GetTopSharedSponsors() []string`

GetTopSharedSponsors returns the TopSharedSponsors field if non-nil, zero value otherwise.

### GetTopSharedSponsorsOk

`func (o *OrgSiteNetworkCompetitorsRow) GetTopSharedSponsorsOk() (*[]string, bool)`

GetTopSharedSponsorsOk returns a tuple with the TopSharedSponsors field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTopSharedSponsors

`func (o *OrgSiteNetworkCompetitorsRow) SetTopSharedSponsors(v []string)`

SetTopSharedSponsors sets TopSharedSponsors field to given value.

### HasTopSharedSponsors

`func (o *OrgSiteNetworkCompetitorsRow) HasTopSharedSponsors() bool`

HasTopSharedSponsors returns a boolean if a field has been set.

### SetTopSharedSponsorsNil

`func (o *OrgSiteNetworkCompetitorsRow) SetTopSharedSponsorsNil(b bool)`

 SetTopSharedSponsorsNil sets the value for TopSharedSponsors to be an explicit nil

### UnsetTopSharedSponsors
`func (o *OrgSiteNetworkCompetitorsRow) UnsetTopSharedSponsors()`

UnsetTopSharedSponsors ensures that no value is present for TopSharedSponsors, not even an explicit nil
### GetTopSharedRegions

`func (o *OrgSiteNetworkCompetitorsRow) GetTopSharedRegions() []string`

GetTopSharedRegions returns the TopSharedRegions field if non-nil, zero value otherwise.

### GetTopSharedRegionsOk

`func (o *OrgSiteNetworkCompetitorsRow) GetTopSharedRegionsOk() (*[]string, bool)`

GetTopSharedRegionsOk returns a tuple with the TopSharedRegions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTopSharedRegions

`func (o *OrgSiteNetworkCompetitorsRow) SetTopSharedRegions(v []string)`

SetTopSharedRegions sets TopSharedRegions field to given value.

### HasTopSharedRegions

`func (o *OrgSiteNetworkCompetitorsRow) HasTopSharedRegions() bool`

HasTopSharedRegions returns a boolean if a field has been set.

### SetTopSharedRegionsNil

`func (o *OrgSiteNetworkCompetitorsRow) SetTopSharedRegionsNil(b bool)`

 SetTopSharedRegionsNil sets the value for TopSharedRegions to be an explicit nil

### UnsetTopSharedRegions
`func (o *OrgSiteNetworkCompetitorsRow) UnsetTopSharedRegions()`

UnsetTopSharedRegions ensures that no value is present for TopSharedRegions, not even an explicit nil
### GetTopSharedConditions

`func (o *OrgSiteNetworkCompetitorsRow) GetTopSharedConditions() []string`

GetTopSharedConditions returns the TopSharedConditions field if non-nil, zero value otherwise.

### GetTopSharedConditionsOk

`func (o *OrgSiteNetworkCompetitorsRow) GetTopSharedConditionsOk() (*[]string, bool)`

GetTopSharedConditionsOk returns a tuple with the TopSharedConditions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTopSharedConditions

`func (o *OrgSiteNetworkCompetitorsRow) SetTopSharedConditions(v []string)`

SetTopSharedConditions sets TopSharedConditions field to given value.

### HasTopSharedConditions

`func (o *OrgSiteNetworkCompetitorsRow) HasTopSharedConditions() bool`

HasTopSharedConditions returns a boolean if a field has been set.

### SetTopSharedConditionsNil

`func (o *OrgSiteNetworkCompetitorsRow) SetTopSharedConditionsNil(b bool)`

 SetTopSharedConditionsNil sets the value for TopSharedConditions to be an explicit nil

### UnsetTopSharedConditions
`func (o *OrgSiteNetworkCompetitorsRow) UnsetTopSharedConditions()`

UnsetTopSharedConditions ensures that no value is present for TopSharedConditions, not even an explicit nil
### GetCompetitorNSiteRecords

`func (o *OrgSiteNetworkCompetitorsRow) GetCompetitorNSiteRecords() int64`

GetCompetitorNSiteRecords returns the CompetitorNSiteRecords field if non-nil, zero value otherwise.

### GetCompetitorNSiteRecordsOk

`func (o *OrgSiteNetworkCompetitorsRow) GetCompetitorNSiteRecordsOk() (*int64, bool)`

GetCompetitorNSiteRecordsOk returns a tuple with the CompetitorNSiteRecords field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCompetitorNSiteRecords

`func (o *OrgSiteNetworkCompetitorsRow) SetCompetitorNSiteRecords(v int64)`

SetCompetitorNSiteRecords sets CompetitorNSiteRecords field to given value.

### HasCompetitorNSiteRecords

`func (o *OrgSiteNetworkCompetitorsRow) HasCompetitorNSiteRecords() bool`

HasCompetitorNSiteRecords returns a boolean if a field has been set.

### SetCompetitorNSiteRecordsNil

`func (o *OrgSiteNetworkCompetitorsRow) SetCompetitorNSiteRecordsNil(b bool)`

 SetCompetitorNSiteRecordsNil sets the value for CompetitorNSiteRecords to be an explicit nil

### UnsetCompetitorNSiteRecords
`func (o *OrgSiteNetworkCompetitorsRow) UnsetCompetitorNSiteRecords()`

UnsetCompetitorNSiteRecords ensures that no value is present for CompetitorNSiteRecords, not even an explicit nil
### GetCompetitorNPlaces

`func (o *OrgSiteNetworkCompetitorsRow) GetCompetitorNPlaces() int64`

GetCompetitorNPlaces returns the CompetitorNPlaces field if non-nil, zero value otherwise.

### GetCompetitorNPlacesOk

`func (o *OrgSiteNetworkCompetitorsRow) GetCompetitorNPlacesOk() (*int64, bool)`

GetCompetitorNPlacesOk returns a tuple with the CompetitorNPlaces field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCompetitorNPlaces

`func (o *OrgSiteNetworkCompetitorsRow) SetCompetitorNPlaces(v int64)`

SetCompetitorNPlaces sets CompetitorNPlaces field to given value.

### HasCompetitorNPlaces

`func (o *OrgSiteNetworkCompetitorsRow) HasCompetitorNPlaces() bool`

HasCompetitorNPlaces returns a boolean if a field has been set.

### SetCompetitorNPlacesNil

`func (o *OrgSiteNetworkCompetitorsRow) SetCompetitorNPlacesNil(b bool)`

 SetCompetitorNPlacesNil sets the value for CompetitorNPlaces to be an explicit nil

### UnsetCompetitorNPlaces
`func (o *OrgSiteNetworkCompetitorsRow) UnsetCompetitorNPlaces()`

UnsetCompetitorNPlaces ensures that no value is present for CompetitorNPlaces, not even an explicit nil
### GetCompetitorNHostedTrials

`func (o *OrgSiteNetworkCompetitorsRow) GetCompetitorNHostedTrials() int64`

GetCompetitorNHostedTrials returns the CompetitorNHostedTrials field if non-nil, zero value otherwise.

### GetCompetitorNHostedTrialsOk

`func (o *OrgSiteNetworkCompetitorsRow) GetCompetitorNHostedTrialsOk() (*int64, bool)`

GetCompetitorNHostedTrialsOk returns a tuple with the CompetitorNHostedTrials field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCompetitorNHostedTrials

`func (o *OrgSiteNetworkCompetitorsRow) SetCompetitorNHostedTrials(v int64)`

SetCompetitorNHostedTrials sets CompetitorNHostedTrials field to given value.

### HasCompetitorNHostedTrials

`func (o *OrgSiteNetworkCompetitorsRow) HasCompetitorNHostedTrials() bool`

HasCompetitorNHostedTrials returns a boolean if a field has been set.

### SetCompetitorNHostedTrialsNil

`func (o *OrgSiteNetworkCompetitorsRow) SetCompetitorNHostedTrialsNil(b bool)`

 SetCompetitorNHostedTrialsNil sets the value for CompetitorNHostedTrials to be an explicit nil

### UnsetCompetitorNHostedTrials
`func (o *OrgSiteNetworkCompetitorsRow) UnsetCompetitorNHostedTrials()`

UnsetCompetitorNHostedTrials ensures that no value is present for CompetitorNHostedTrials, not even an explicit nil
### GetCompetitorNRecentTrials

`func (o *OrgSiteNetworkCompetitorsRow) GetCompetitorNRecentTrials() int32`

GetCompetitorNRecentTrials returns the CompetitorNRecentTrials field if non-nil, zero value otherwise.

### GetCompetitorNRecentTrialsOk

`func (o *OrgSiteNetworkCompetitorsRow) GetCompetitorNRecentTrialsOk() (*int32, bool)`

GetCompetitorNRecentTrialsOk returns a tuple with the CompetitorNRecentTrials field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCompetitorNRecentTrials

`func (o *OrgSiteNetworkCompetitorsRow) SetCompetitorNRecentTrials(v int32)`

SetCompetitorNRecentTrials sets CompetitorNRecentTrials field to given value.

### HasCompetitorNRecentTrials

`func (o *OrgSiteNetworkCompetitorsRow) HasCompetitorNRecentTrials() bool`

HasCompetitorNRecentTrials returns a boolean if a field has been set.

### SetCompetitorNRecentTrialsNil

`func (o *OrgSiteNetworkCompetitorsRow) SetCompetitorNRecentTrialsNil(b bool)`

 SetCompetitorNRecentTrialsNil sets the value for CompetitorNRecentTrials to be an explicit nil

### UnsetCompetitorNRecentTrials
`func (o *OrgSiteNetworkCompetitorsRow) UnsetCompetitorNRecentTrials()`

UnsetCompetitorNRecentTrials ensures that no value is present for CompetitorNRecentTrials, not even an explicit nil
### GetCompetitorLastStartYear

`func (o *OrgSiteNetworkCompetitorsRow) GetCompetitorLastStartYear() int32`

GetCompetitorLastStartYear returns the CompetitorLastStartYear field if non-nil, zero value otherwise.

### GetCompetitorLastStartYearOk

`func (o *OrgSiteNetworkCompetitorsRow) GetCompetitorLastStartYearOk() (*int32, bool)`

GetCompetitorLastStartYearOk returns a tuple with the CompetitorLastStartYear field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCompetitorLastStartYear

`func (o *OrgSiteNetworkCompetitorsRow) SetCompetitorLastStartYear(v int32)`

SetCompetitorLastStartYear sets CompetitorLastStartYear field to given value.

### HasCompetitorLastStartYear

`func (o *OrgSiteNetworkCompetitorsRow) HasCompetitorLastStartYear() bool`

HasCompetitorLastStartYear returns a boolean if a field has been set.

### SetCompetitorLastStartYearNil

`func (o *OrgSiteNetworkCompetitorsRow) SetCompetitorLastStartYearNil(b bool)`

 SetCompetitorLastStartYearNil sets the value for CompetitorLastStartYear to be an explicit nil

### UnsetCompetitorLastStartYear
`func (o *OrgSiteNetworkCompetitorsRow) UnsetCompetitorLastStartYear()`

UnsetCompetitorLastStartYear ensures that no value is present for CompetitorLastStartYear, not even an explicit nil
### GetNSubjectRecentTrials

`func (o *OrgSiteNetworkCompetitorsRow) GetNSubjectRecentTrials() int32`

GetNSubjectRecentTrials returns the NSubjectRecentTrials field if non-nil, zero value otherwise.

### GetNSubjectRecentTrialsOk

`func (o *OrgSiteNetworkCompetitorsRow) GetNSubjectRecentTrialsOk() (*int32, bool)`

GetNSubjectRecentTrialsOk returns a tuple with the NSubjectRecentTrials field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNSubjectRecentTrials

`func (o *OrgSiteNetworkCompetitorsRow) SetNSubjectRecentTrials(v int32)`

SetNSubjectRecentTrials sets NSubjectRecentTrials field to given value.

### HasNSubjectRecentTrials

`func (o *OrgSiteNetworkCompetitorsRow) HasNSubjectRecentTrials() bool`

HasNSubjectRecentTrials returns a boolean if a field has been set.

### SetNSubjectRecentTrialsNil

`func (o *OrgSiteNetworkCompetitorsRow) SetNSubjectRecentTrialsNil(b bool)`

 SetNSubjectRecentTrialsNil sets the value for NSubjectRecentTrials to be an explicit nil

### UnsetNSubjectRecentTrials
`func (o *OrgSiteNetworkCompetitorsRow) UnsetNSubjectRecentTrials()`

UnsetNSubjectRecentTrials ensures that no value is present for NSubjectRecentTrials, not even an explicit nil
### GetNSubjectRegions

`func (o *OrgSiteNetworkCompetitorsRow) GetNSubjectRegions() int32`

GetNSubjectRegions returns the NSubjectRegions field if non-nil, zero value otherwise.

### GetNSubjectRegionsOk

`func (o *OrgSiteNetworkCompetitorsRow) GetNSubjectRegionsOk() (*int32, bool)`

GetNSubjectRegionsOk returns a tuple with the NSubjectRegions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNSubjectRegions

`func (o *OrgSiteNetworkCompetitorsRow) SetNSubjectRegions(v int32)`

SetNSubjectRegions sets NSubjectRegions field to given value.

### HasNSubjectRegions

`func (o *OrgSiteNetworkCompetitorsRow) HasNSubjectRegions() bool`

HasNSubjectRegions returns a boolean if a field has been set.

### SetNSubjectRegionsNil

`func (o *OrgSiteNetworkCompetitorsRow) SetNSubjectRegionsNil(b bool)`

 SetNSubjectRegionsNil sets the value for NSubjectRegions to be an explicit nil

### UnsetNSubjectRegions
`func (o *OrgSiteNetworkCompetitorsRow) UnsetNSubjectRegions()`

UnsetNSubjectRegions ensures that no value is present for NSubjectRegions, not even an explicit nil
### GetWindowStartYear

`func (o *OrgSiteNetworkCompetitorsRow) GetWindowStartYear() int32`

GetWindowStartYear returns the WindowStartYear field if non-nil, zero value otherwise.

### GetWindowStartYearOk

`func (o *OrgSiteNetworkCompetitorsRow) GetWindowStartYearOk() (*int32, bool)`

GetWindowStartYearOk returns a tuple with the WindowStartYear field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWindowStartYear

`func (o *OrgSiteNetworkCompetitorsRow) SetWindowStartYear(v int32)`

SetWindowStartYear sets WindowStartYear field to given value.

### HasWindowStartYear

`func (o *OrgSiteNetworkCompetitorsRow) HasWindowStartYear() bool`

HasWindowStartYear returns a boolean if a field has been set.

### SetWindowStartYearNil

`func (o *OrgSiteNetworkCompetitorsRow) SetWindowStartYearNil(b bool)`

 SetWindowStartYearNil sets the value for WindowStartYear to be an explicit nil

### UnsetWindowStartYear
`func (o *OrgSiteNetworkCompetitorsRow) UnsetWindowStartYear()`

UnsetWindowStartYear ensures that no value is present for WindowStartYear, not even an explicit nil
### GetMethodVersion

`func (o *OrgSiteNetworkCompetitorsRow) GetMethodVersion() string`

GetMethodVersion returns the MethodVersion field if non-nil, zero value otherwise.

### GetMethodVersionOk

`func (o *OrgSiteNetworkCompetitorsRow) GetMethodVersionOk() (*string, bool)`

GetMethodVersionOk returns a tuple with the MethodVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMethodVersion

`func (o *OrgSiteNetworkCompetitorsRow) SetMethodVersion(v string)`

SetMethodVersion sets MethodVersion field to given value.

### HasMethodVersion

`func (o *OrgSiteNetworkCompetitorsRow) HasMethodVersion() bool`

HasMethodVersion returns a boolean if a field has been set.

### SetMethodVersionNil

`func (o *OrgSiteNetworkCompetitorsRow) SetMethodVersionNil(b bool)`

 SetMethodVersionNil sets the value for MethodVersion to be an explicit nil

### UnsetMethodVersion
`func (o *OrgSiteNetworkCompetitorsRow) UnsetMethodVersion()`

UnsetMethodVersion ensures that no value is present for MethodVersion, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



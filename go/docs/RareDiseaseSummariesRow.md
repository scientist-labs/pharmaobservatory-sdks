# RareDiseaseSummariesRow

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**OrphaCode** | Pointer to **NullableString** | The ORPHA code of the disease, the digits in the web page address (/rare-diseases/558). The entry key of the rare_diseases object type. | [optional] 
**SourceKey** | Pointer to **NullableString** | The summary source. Today always medlineplus_genetics. | [optional] 
**SourceTitle** | Pointer to **NullableString** | The title of the source page, as the publisher gives it. A page broader than the disease reads as what it is. | [optional] 
**SourceUrl** | Pointer to **NullableString** | The address of the original page at the publisher. | [optional] 
**SummaryParagraphs** | Pointer to **[]string** | The summary as plain text, one element per paragraph. A line break inside a paragraph (a bulleted list) is a newline. | [optional] 
**SummaryText** | Pointer to **NullableString** | The same paragraphs joined by a blank line. | [optional] 
**ReviewedOn** | Pointer to **NullableString** | The first day of the month the publisher last reviewed the page. | [optional] 
**TitleMatchesDiseaseName** | Pointer to **NullableBool** | True when the page&#39;s title or one of its synonyms is the disease&#39;s preferred name or an alias. | [optional] 
**MatchBasis** | Pointer to **NullableString** | How the page was matched: name_and_code, the name and at least one exact OMIM or UMLS code. A code match without a name match is never served. | [optional] 
**SourceRelease** | Pointer to **NullableString** | The load of the publisher&#39;s file this row was read from. | [optional] 
**LicenseName** | Pointer to **NullableString** | The licence of the text. | [optional] 
**Attribution** | Pointer to **NullableString** | The credit every surface that shows the text must carry. | [optional] 

## Methods

### NewRareDiseaseSummariesRow

`func NewRareDiseaseSummariesRow() *RareDiseaseSummariesRow`

NewRareDiseaseSummariesRow instantiates a new RareDiseaseSummariesRow object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewRareDiseaseSummariesRowWithDefaults

`func NewRareDiseaseSummariesRowWithDefaults() *RareDiseaseSummariesRow`

NewRareDiseaseSummariesRowWithDefaults instantiates a new RareDiseaseSummariesRow object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetOrphaCode

`func (o *RareDiseaseSummariesRow) GetOrphaCode() string`

GetOrphaCode returns the OrphaCode field if non-nil, zero value otherwise.

### GetOrphaCodeOk

`func (o *RareDiseaseSummariesRow) GetOrphaCodeOk() (*string, bool)`

GetOrphaCodeOk returns a tuple with the OrphaCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrphaCode

`func (o *RareDiseaseSummariesRow) SetOrphaCode(v string)`

SetOrphaCode sets OrphaCode field to given value.

### HasOrphaCode

`func (o *RareDiseaseSummariesRow) HasOrphaCode() bool`

HasOrphaCode returns a boolean if a field has been set.

### SetOrphaCodeNil

`func (o *RareDiseaseSummariesRow) SetOrphaCodeNil(b bool)`

 SetOrphaCodeNil sets the value for OrphaCode to be an explicit nil

### UnsetOrphaCode
`func (o *RareDiseaseSummariesRow) UnsetOrphaCode()`

UnsetOrphaCode ensures that no value is present for OrphaCode, not even an explicit nil
### GetSourceKey

`func (o *RareDiseaseSummariesRow) GetSourceKey() string`

GetSourceKey returns the SourceKey field if non-nil, zero value otherwise.

### GetSourceKeyOk

`func (o *RareDiseaseSummariesRow) GetSourceKeyOk() (*string, bool)`

GetSourceKeyOk returns a tuple with the SourceKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceKey

`func (o *RareDiseaseSummariesRow) SetSourceKey(v string)`

SetSourceKey sets SourceKey field to given value.

### HasSourceKey

`func (o *RareDiseaseSummariesRow) HasSourceKey() bool`

HasSourceKey returns a boolean if a field has been set.

### SetSourceKeyNil

`func (o *RareDiseaseSummariesRow) SetSourceKeyNil(b bool)`

 SetSourceKeyNil sets the value for SourceKey to be an explicit nil

### UnsetSourceKey
`func (o *RareDiseaseSummariesRow) UnsetSourceKey()`

UnsetSourceKey ensures that no value is present for SourceKey, not even an explicit nil
### GetSourceTitle

`func (o *RareDiseaseSummariesRow) GetSourceTitle() string`

GetSourceTitle returns the SourceTitle field if non-nil, zero value otherwise.

### GetSourceTitleOk

`func (o *RareDiseaseSummariesRow) GetSourceTitleOk() (*string, bool)`

GetSourceTitleOk returns a tuple with the SourceTitle field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceTitle

`func (o *RareDiseaseSummariesRow) SetSourceTitle(v string)`

SetSourceTitle sets SourceTitle field to given value.

### HasSourceTitle

`func (o *RareDiseaseSummariesRow) HasSourceTitle() bool`

HasSourceTitle returns a boolean if a field has been set.

### SetSourceTitleNil

`func (o *RareDiseaseSummariesRow) SetSourceTitleNil(b bool)`

 SetSourceTitleNil sets the value for SourceTitle to be an explicit nil

### UnsetSourceTitle
`func (o *RareDiseaseSummariesRow) UnsetSourceTitle()`

UnsetSourceTitle ensures that no value is present for SourceTitle, not even an explicit nil
### GetSourceUrl

`func (o *RareDiseaseSummariesRow) GetSourceUrl() string`

GetSourceUrl returns the SourceUrl field if non-nil, zero value otherwise.

### GetSourceUrlOk

`func (o *RareDiseaseSummariesRow) GetSourceUrlOk() (*string, bool)`

GetSourceUrlOk returns a tuple with the SourceUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceUrl

`func (o *RareDiseaseSummariesRow) SetSourceUrl(v string)`

SetSourceUrl sets SourceUrl field to given value.

### HasSourceUrl

`func (o *RareDiseaseSummariesRow) HasSourceUrl() bool`

HasSourceUrl returns a boolean if a field has been set.

### SetSourceUrlNil

`func (o *RareDiseaseSummariesRow) SetSourceUrlNil(b bool)`

 SetSourceUrlNil sets the value for SourceUrl to be an explicit nil

### UnsetSourceUrl
`func (o *RareDiseaseSummariesRow) UnsetSourceUrl()`

UnsetSourceUrl ensures that no value is present for SourceUrl, not even an explicit nil
### GetSummaryParagraphs

`func (o *RareDiseaseSummariesRow) GetSummaryParagraphs() []string`

GetSummaryParagraphs returns the SummaryParagraphs field if non-nil, zero value otherwise.

### GetSummaryParagraphsOk

`func (o *RareDiseaseSummariesRow) GetSummaryParagraphsOk() (*[]string, bool)`

GetSummaryParagraphsOk returns a tuple with the SummaryParagraphs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSummaryParagraphs

`func (o *RareDiseaseSummariesRow) SetSummaryParagraphs(v []string)`

SetSummaryParagraphs sets SummaryParagraphs field to given value.

### HasSummaryParagraphs

`func (o *RareDiseaseSummariesRow) HasSummaryParagraphs() bool`

HasSummaryParagraphs returns a boolean if a field has been set.

### SetSummaryParagraphsNil

`func (o *RareDiseaseSummariesRow) SetSummaryParagraphsNil(b bool)`

 SetSummaryParagraphsNil sets the value for SummaryParagraphs to be an explicit nil

### UnsetSummaryParagraphs
`func (o *RareDiseaseSummariesRow) UnsetSummaryParagraphs()`

UnsetSummaryParagraphs ensures that no value is present for SummaryParagraphs, not even an explicit nil
### GetSummaryText

`func (o *RareDiseaseSummariesRow) GetSummaryText() string`

GetSummaryText returns the SummaryText field if non-nil, zero value otherwise.

### GetSummaryTextOk

`func (o *RareDiseaseSummariesRow) GetSummaryTextOk() (*string, bool)`

GetSummaryTextOk returns a tuple with the SummaryText field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSummaryText

`func (o *RareDiseaseSummariesRow) SetSummaryText(v string)`

SetSummaryText sets SummaryText field to given value.

### HasSummaryText

`func (o *RareDiseaseSummariesRow) HasSummaryText() bool`

HasSummaryText returns a boolean if a field has been set.

### SetSummaryTextNil

`func (o *RareDiseaseSummariesRow) SetSummaryTextNil(b bool)`

 SetSummaryTextNil sets the value for SummaryText to be an explicit nil

### UnsetSummaryText
`func (o *RareDiseaseSummariesRow) UnsetSummaryText()`

UnsetSummaryText ensures that no value is present for SummaryText, not even an explicit nil
### GetReviewedOn

`func (o *RareDiseaseSummariesRow) GetReviewedOn() string`

GetReviewedOn returns the ReviewedOn field if non-nil, zero value otherwise.

### GetReviewedOnOk

`func (o *RareDiseaseSummariesRow) GetReviewedOnOk() (*string, bool)`

GetReviewedOnOk returns a tuple with the ReviewedOn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReviewedOn

`func (o *RareDiseaseSummariesRow) SetReviewedOn(v string)`

SetReviewedOn sets ReviewedOn field to given value.

### HasReviewedOn

`func (o *RareDiseaseSummariesRow) HasReviewedOn() bool`

HasReviewedOn returns a boolean if a field has been set.

### SetReviewedOnNil

`func (o *RareDiseaseSummariesRow) SetReviewedOnNil(b bool)`

 SetReviewedOnNil sets the value for ReviewedOn to be an explicit nil

### UnsetReviewedOn
`func (o *RareDiseaseSummariesRow) UnsetReviewedOn()`

UnsetReviewedOn ensures that no value is present for ReviewedOn, not even an explicit nil
### GetTitleMatchesDiseaseName

`func (o *RareDiseaseSummariesRow) GetTitleMatchesDiseaseName() bool`

GetTitleMatchesDiseaseName returns the TitleMatchesDiseaseName field if non-nil, zero value otherwise.

### GetTitleMatchesDiseaseNameOk

`func (o *RareDiseaseSummariesRow) GetTitleMatchesDiseaseNameOk() (*bool, bool)`

GetTitleMatchesDiseaseNameOk returns a tuple with the TitleMatchesDiseaseName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitleMatchesDiseaseName

`func (o *RareDiseaseSummariesRow) SetTitleMatchesDiseaseName(v bool)`

SetTitleMatchesDiseaseName sets TitleMatchesDiseaseName field to given value.

### HasTitleMatchesDiseaseName

`func (o *RareDiseaseSummariesRow) HasTitleMatchesDiseaseName() bool`

HasTitleMatchesDiseaseName returns a boolean if a field has been set.

### SetTitleMatchesDiseaseNameNil

`func (o *RareDiseaseSummariesRow) SetTitleMatchesDiseaseNameNil(b bool)`

 SetTitleMatchesDiseaseNameNil sets the value for TitleMatchesDiseaseName to be an explicit nil

### UnsetTitleMatchesDiseaseName
`func (o *RareDiseaseSummariesRow) UnsetTitleMatchesDiseaseName()`

UnsetTitleMatchesDiseaseName ensures that no value is present for TitleMatchesDiseaseName, not even an explicit nil
### GetMatchBasis

`func (o *RareDiseaseSummariesRow) GetMatchBasis() string`

GetMatchBasis returns the MatchBasis field if non-nil, zero value otherwise.

### GetMatchBasisOk

`func (o *RareDiseaseSummariesRow) GetMatchBasisOk() (*string, bool)`

GetMatchBasisOk returns a tuple with the MatchBasis field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMatchBasis

`func (o *RareDiseaseSummariesRow) SetMatchBasis(v string)`

SetMatchBasis sets MatchBasis field to given value.

### HasMatchBasis

`func (o *RareDiseaseSummariesRow) HasMatchBasis() bool`

HasMatchBasis returns a boolean if a field has been set.

### SetMatchBasisNil

`func (o *RareDiseaseSummariesRow) SetMatchBasisNil(b bool)`

 SetMatchBasisNil sets the value for MatchBasis to be an explicit nil

### UnsetMatchBasis
`func (o *RareDiseaseSummariesRow) UnsetMatchBasis()`

UnsetMatchBasis ensures that no value is present for MatchBasis, not even an explicit nil
### GetSourceRelease

`func (o *RareDiseaseSummariesRow) GetSourceRelease() string`

GetSourceRelease returns the SourceRelease field if non-nil, zero value otherwise.

### GetSourceReleaseOk

`func (o *RareDiseaseSummariesRow) GetSourceReleaseOk() (*string, bool)`

GetSourceReleaseOk returns a tuple with the SourceRelease field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceRelease

`func (o *RareDiseaseSummariesRow) SetSourceRelease(v string)`

SetSourceRelease sets SourceRelease field to given value.

### HasSourceRelease

`func (o *RareDiseaseSummariesRow) HasSourceRelease() bool`

HasSourceRelease returns a boolean if a field has been set.

### SetSourceReleaseNil

`func (o *RareDiseaseSummariesRow) SetSourceReleaseNil(b bool)`

 SetSourceReleaseNil sets the value for SourceRelease to be an explicit nil

### UnsetSourceRelease
`func (o *RareDiseaseSummariesRow) UnsetSourceRelease()`

UnsetSourceRelease ensures that no value is present for SourceRelease, not even an explicit nil
### GetLicenseName

`func (o *RareDiseaseSummariesRow) GetLicenseName() string`

GetLicenseName returns the LicenseName field if non-nil, zero value otherwise.

### GetLicenseNameOk

`func (o *RareDiseaseSummariesRow) GetLicenseNameOk() (*string, bool)`

GetLicenseNameOk returns a tuple with the LicenseName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLicenseName

`func (o *RareDiseaseSummariesRow) SetLicenseName(v string)`

SetLicenseName sets LicenseName field to given value.

### HasLicenseName

`func (o *RareDiseaseSummariesRow) HasLicenseName() bool`

HasLicenseName returns a boolean if a field has been set.

### SetLicenseNameNil

`func (o *RareDiseaseSummariesRow) SetLicenseNameNil(b bool)`

 SetLicenseNameNil sets the value for LicenseName to be an explicit nil

### UnsetLicenseName
`func (o *RareDiseaseSummariesRow) UnsetLicenseName()`

UnsetLicenseName ensures that no value is present for LicenseName, not even an explicit nil
### GetAttribution

`func (o *RareDiseaseSummariesRow) GetAttribution() string`

GetAttribution returns the Attribution field if non-nil, zero value otherwise.

### GetAttributionOk

`func (o *RareDiseaseSummariesRow) GetAttributionOk() (*string, bool)`

GetAttributionOk returns a tuple with the Attribution field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAttribution

`func (o *RareDiseaseSummariesRow) SetAttribution(v string)`

SetAttribution sets Attribution field to given value.

### HasAttribution

`func (o *RareDiseaseSummariesRow) HasAttribution() bool`

HasAttribution returns a boolean if a field has been set.

### SetAttributionNil

`func (o *RareDiseaseSummariesRow) SetAttributionNil(b bool)`

 SetAttributionNil sets the value for Attribution to be an explicit nil

### UnsetAttribution
`func (o *RareDiseaseSummariesRow) UnsetAttribution()`

UnsetAttribution ensures that no value is present for Attribution, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



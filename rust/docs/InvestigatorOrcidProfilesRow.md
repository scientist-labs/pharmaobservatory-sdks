# InvestigatorOrcidProfilesRow

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**investigator_person_id** | Option<**String**> | The investigator's resolved person key, the id in the web page address (/people/<id>). The entry key of the investigators object type. | [optional]
**orcid** | Option<**String**> | The bare ORCID iD (0000-0000-0000-000X). | [optional]
**orcid_url** | Option<**String**> | The public ORCID record, https://orcid.org/<iD>. | [optional]
**keywords** | Option<**Vec<String>**> | The keywords the researcher made public on ORCID, sorted; empty when there are none. | [optional]
**researcher_urls** | Option<**Vec<String>**> | The researcher URLs made public on ORCID, http and https only, sorted; empty when there are none. | [optional]
**n_keywords** | Option<**i32**> | The number of keywords. | [optional]
**n_researcher_urls** | Option<**i32**> | The number of researcher URLs. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



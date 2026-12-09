# PaperPkgOrcidsRow

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pmid** | Option<**String**> | The held paper's PubMed id: the entry key for the papers object type. | [optional]
**author_seq** | Option<**i32**> | The 1-based author position on the byline. | [optional]
**byline_name** | Option<**String**> | The author's name as the byline gives it. | [optional]
**pkg_orcid** | Option<**String**> | The ORCID iD PubMed Knowledge Graph names at this position: ORCID via PKG, a lower tier than nlm_orcid. | [optional]
**nlm_orcid** | Option<**String**> | The ORCID the NLM XML carries on this byline, null when it carries none. Never merged with pkg_orcid. | [optional]
**nlm_relation** | Option<**String**> | nlm_absent when the byline has no NLM ORCID, nlm_same when it equals pkg_orcid, nlm_differs when it differs. | [optional]
**release_id** | Option<**String**> | The PubMed Knowledge Graph release the row came from. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# PaperCitationsRow

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pmid** | Option<**String**> | The held paper's PubMed id: the entry key for the papers object type. | [optional]
**direction** | Option<**String**> | cites when other_pmid is a paper pmid cites; cited_by when other_pmid cites pmid. | [optional]
**other_pmid** | Option<**String**> | The PubMed id of the paper at the other end of the citation. | [optional]
**other_held** | Option<**bool**> | True when the literature core holds the other paper, so its title, journal, year and study design are filled. | [optional]
**other_title** | Option<**String**> | The other paper's title when held; null otherwise. | [optional]
**other_journal** | Option<**String**> | The other paper's journal title when held; null otherwise. | [optional]
**other_pub_year** | Option<**i32**> | The other paper's publication year when held; null otherwise. | [optional]
**other_evidence_type** | Option<**String**> | The other paper's study-design label when held; null otherwise. | [optional]
**release_id** | Option<**String**> | The PubMed Knowledge Graph release the edge came from. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



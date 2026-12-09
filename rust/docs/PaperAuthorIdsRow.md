# PaperAuthorIdsRow

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pmid** | Option<**String**> | The held paper's PubMed id: the entry key for the papers object type. | [optional]
**author_seq** | Option<**i32**> | The byline position of the author on the paper, 1 for the first author. | [optional]
**author_name** | Option<**String**> | The author's name as PubMed prints it on this byline. PKG supplies no name; this is not a name for the author id. | [optional]
**aid** | Option<**i32**> | The PKG author id on this byline, never 0. A probabilistic identity, not an ORCID. | [optional]
**h_index** | Option<**i32**> | PKG's h-index for the author id over all of PubMed, by the PKG release. | [optional]
**paper_num** | Option<**i32**> | PKG's count of papers under the author id over all of PubMed. Differs from the number of papers the literature core holds under it. | [optional]
**begin_year** | Option<**i32**> | The first publication year PKG records for the author id. | [optional]
**recent_year** | Option<**i32**> | The most recent publication year PKG records for the author id. | [optional]
**release_id** | Option<**String**> | The PubMed Knowledge Graph release the id came from. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



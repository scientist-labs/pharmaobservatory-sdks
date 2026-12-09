# PersonAuthorIdsRow

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**investigator_person_id** | Option<**String**> | The investigator's resolved person key, the id in the web page address (/people/<id>). The entry key of the investigators object type. | [optional]
**aid** | Option<**i32**> | The PKG author id, never 0. | [optional]
**n_linked_bylines** | Option<**i32**> | How many of the person's already-linked bylines carry this author id. | [optional]
**link_bases** | Option<**String**> | How the person was linked to those bylines, comma-joined: ledger, orcid, trial_corroborated. | [optional]
**h_index** | Option<**i32**> | PKG's h-index for the author id over all of PubMed. | [optional]
**paper_num** | Option<**i32**> | PKG's count of papers under the author id over all of PubMed. | [optional]
**begin_year** | Option<**i32**> | The first publication year PKG records for the author id. | [optional]
**recent_year** | Option<**i32**> | The most recent publication year PKG records for the author id. | [optional]
**n_held_papers_same_aid** | Option<**i32**> | Held papers PKG puts under this author id. | [optional]
**n_held_papers_not_linked** | Option<**i32**> | Of n_held_papers_same_aid, the papers that are not among this person's linked papers. | [optional]
**release_id** | Option<**String**> | The PubMed Knowledge Graph release the id came from. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



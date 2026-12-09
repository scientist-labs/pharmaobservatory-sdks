# PapersRow

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pmid** | Option<**String**> | The PubMed id: the entry key for the papers object type. | [optional]
**title** | Option<**String**> | The paper's title. | [optional]
**journal_title** | Option<**String**> | The journal's title. | [optional]
**pub_year** | Option<**i32**> | The publication year. | [optional]
**evidence_type** | Option<**String**> | The paper's study-design label, one normalized publication type by study-design priority. | [optional]
**n_cites** | Option<**i32**> | How many papers this paper cites, as PubMed Knowledge Graph holds the edges; null when it holds no edge for the paper. | [optional]
**n_cites_held** | Option<**i32**> | Of n_cites, how many cited papers the literature core holds; null when PubMed Knowledge Graph holds no edge for the paper. | [optional]
**n_cited_by** | Option<**i32**> | How many papers cite this paper, as PubMed Knowledge Graph holds the edges; null when it holds no edge for the paper. | [optional]
**n_cited_by_held** | Option<**i32**> | Of n_cited_by, how many citing papers the literature core holds; null when PubMed Knowledge Graph holds no edge for the paper. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



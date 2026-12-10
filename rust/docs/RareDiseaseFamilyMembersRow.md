# RareDiseaseFamilyMembersRow

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**family_member_id** | Option<**String**> | The identifier of the (family, disease) pair. | [optional]
**orpha_code** | Option<**String**> | The ORPHA code of the member disease. The entry key of the rare_diseases object type. | [optional]
**family_id** | Option<**String**> | The MONDO identifier of the family, the key of rare_disease_families. | [optional]
**family_name** | Option<**String**> | The family's name as MONDO files it. | [optional]
**preferred_name** | Option<**String**> | The member disease's preferred English name. | [optional]
**concept_type** | Option<**String**> | What kind of Orphanet concept the member is (group, disease or subtype); null when the source gives none. | [optional]
**min_distance** | Option<**i32**> | How far below the family the disease sits, at least 1. | [optional]
**membership_basis** | Option<**String**> | How the disease reaches the family: mondo_exact (its own Exact MONDO term is below the family) or ordo_parent (it has no such term, and the nearest Orphanet parent that has one is below the family). | [optional]
**is_primary_family** | Option<**bool**> | True for the one family of this disease its page links to (see the dataset notes for the rule). | [optional]
**onset_labels** | Option<**Vec<String>**> | The ages of onset Orphanet states for the disease, in life-stage order; null when it states none. | [optional]
**inheritance_labels** | Option<**Vec<String>**> | The inheritance modes Orphanet states for the disease; null when it states none. | [optional]
**classification_label** | Option<**String**> | Orphanet's broad classification of the disease (its preferential parent in the Orphanet linearisation); null when it has none. | [optional]
**classification_orpha_code** | Option<**String**> | The ORPHA code of the classification concept. | [optional]
**source_release** | Option<**String**> | The MONDO release the membership was read from. | [optional]
**source_url** | Option<**String**> | The URL of the MONDO source the row was read from. | [optional]
**license_name** | Option<**String**> | The licence of the MONDO release. | [optional]
**attribution** | Option<**String**> | The attribution line the sources require; quote it with any figure taken from the row. | [optional]
**trials** | Option<**i64**> | The clinical trials whose own condition list names the disease under an exact mapping: the figure the disease page and the family page print, and the paid MCP tool returns. Null when the disease has no exact mapping or no trials figure, so it differs from rare_diseases.n_trials_exact_direct, which is 0 for such a disease; 0 here means an exact mapping that reaches no trial. Count within this column only. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



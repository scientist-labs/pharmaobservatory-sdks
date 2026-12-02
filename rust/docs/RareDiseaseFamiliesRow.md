# RareDiseaseFamiliesRow

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**family_id** | Option<**String**> | The family's MONDO identifier (MONDO:0005298). The key of rare_disease_family_members. | [optional]
**family_name** | Option<**String**> | The MONDO term's name as filed, with its own capitalisation and any oddities. | [optional]
**slug** | Option<**String**> | A stable lower-case name for the family, the same rule as the rare disease slug; the MONDO digits are appended when two families would share one. | [optional]
**mondo_depth** | Option<**i32**> | The family term's shortest distance to a MONDO root, in subClassOf steps. | [optional]
**member_count** | Option<**i32**> | How many active rare diseases sit strictly below the family, on either membership basis. | [optional]
**disease_count** | Option<**i32**> | member_count plus the family's own Orphanet concept or concepts, counted once each. | [optional]
**disease_with_organisation_count** | Option<**i32**> | Of disease_count, how many rare diseases at least one organisation declares. | [optional]
**child_family_count** | Option<**i32**> | How many MONDO terms in the graph are a direct child of the family's term, families or not. | [optional]
**parent_kind** | Option<**String**> | What the family's own term is: rare_disease (an active Orphanet concept), condition (a MeSH condition with no such concept) or mondo_term (neither). | [optional]
**parent_orpha_code** | Option<**String**> | The ORPHA code of the family's own term when it is an active Orphanet concept; null otherwise. | [optional]
**parent_condition_ui** | Option<**String**> | The MeSH condition id the family's own term cross-references, where one resolves; null otherwise. | [optional]
**parent_is_listed** | Option<**bool**> | True when the family's own term has a page on findsupportfor.com: an active Orphanet concept, or a condition the organisation search has covered. False for a bare MONDO term and for a condition not yet searched. | [optional]
**organisation_count** | Option<**i32**> | Distinct patient organisations that declare a disease in the family (or the family's own condition when it is listed), each counted once however many of the diseases it declares. | [optional]
**organisation_serves_count** | Option<**i32**> | Of organisation_count, those with at least one declared edge in the family judged as serving people with the disease; the rest are unclear or not yet judged and are still counted in organisation_count. | [optional]
**family_organisation_count** | Option<**i32**> | Of organisation_count, the organisations that declare the family's own disease (an Orphanet concept whose MONDO term is the family, or the family's own condition when it is listed), as against only a disease below it. The rows are on rare_disease_family_organisations. | [optional]
**source_release** | Option<**String**> | The MONDO release the family was read from. | [optional]
**source_url** | Option<**String**> | The URL of the MONDO source the row was read from. | [optional]
**license_name** | Option<**String**> | The licence of the MONDO release. | [optional]
**attribution** | Option<**String**> | The attribution line the sources require (the Orphanet alignment and the MONDO release); quote it with any figure taken from the row. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



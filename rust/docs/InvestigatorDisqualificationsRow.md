# InvestigatorDisqualificationsRow

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**investigator_person_id** | Option<**String**> | The investigator's resolved person key, the id in the web page address (/people/<id>). The entry key of the investigators object type. | [optional]
**disqualification_id** | Option<**String**> | The listed proceeding's id (a hash of the listed name and the FDA center). | [optional]
**listed_name** | Option<**String**> | The investigator's name as the FDA list files it ('last, first, degree'). | [optional]
**city** | Option<**String**> | The city FDA lists for the investigator (null when the list gives none). | [optional]
**state** | Option<**String**> | The state FDA lists for the investigator, as filed. | [optional]
**center** | Option<**String**> | The FDA center that ran the proceeding, as filed (CDER, CBER, CDRH or CVM). | [optional]
**status_label** | Option<**String**> | The proceeding's status exactly as the FDA lists it, without the footnote marker. | [optional]
**status_group** | Option<**String**> | A grouping of status_label for filtering: disqualified (Disqualified, Totally Restricted), restricted, restrictions_removed, reinstated, not_disqualified, adequate_assurances or other. | [optional]
**status_date** | Option<[**String**](string.md)> | The date of the status (null when the list gives none). | [optional]
**nidpoe_date** | Option<[**String**](string.md)> | The date the notice of initiation of disqualification proceedings and opportunity to explain (NIDPOE) was issued. | [optional]
**nidpoe_url** | Option<**String**> | A link to the NIDPOE letter on the FDA website. | [optional]
**nooh_date** | Option<[**String**](string.md)> | The date the notice of opportunity for hearing (NOOH) was issued. | [optional]
**nooh_url** | Option<**String**> | A link to the NOOH letter on the FDA website. | [optional]
**commissioner_decision_date** | Option<[**String**](string.md)> | The date of the Commissioner's decision. | [optional]
**commissioner_decision_url** | Option<**String**> | A link to the Commissioner's decision on the FDA website. | [optional]
**match_tier** | Option<**String**> | How the listed investigator was matched to the person: curated (a reviewer recorded the decision), high (one person has this name and the listed city agrees), medium (several people share the name and exactly one agrees with the listed city, or the match used a middle-initial-tolerant name), low (a bare-name match that reaches exactly one person, nothing corroborates it). An ambiguous or unresolved name has no person and no row here. | [optional]
**match_basis** | Option<**String**> | Why the tier holds: decision for curated; the strongest city evidence that agreed (site_city, npi_city; at medium prefixed strict_ or loose_ for the name rung), or for low name_only or name_only_state (the state agrees, the city does not). | [optional]
**source_url** | Option<**String**> | A link to the FDA proceedings page. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



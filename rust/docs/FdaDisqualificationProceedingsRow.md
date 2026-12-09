# FdaDisqualificationProceedingsRow

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**disqualification_id** | Option<**String**> | The listed proceeding's id (a hash of the listed name and the FDA center). | [optional]
**listed_name** | Option<**String**> | The investigator's name as the FDA list files it ('last, first, degree'). | [optional]
**city** | Option<**String**> | The city FDA lists for the investigator (null when the list gives none). | [optional]
**state** | Option<**String**> | The state FDA lists for the investigator, as filed (a few rows carry a Canadian province or a malformed value). | [optional]
**center** | Option<**String**> | The FDA center that ran the proceeding, as filed. | [optional]
**status** | Option<**String**> | The status exactly as filed, including a trailing footnote marker where the list carries one. | [optional]
**status_label** | Option<**String**> | The status without the footnote marker. | [optional]
**status_group** | Option<**String**> | A grouping of status_label for filtering: disqualified (Disqualified, Totally Restricted), restricted, restrictions_removed, reinstated, not_disqualified, adequate_assurances or other. | [optional]
**status_date** | Option<[**String**](string.md)> | The date of the status (null when the list gives none). | [optional]
**nidpoe_date** | Option<[**String**](string.md)> | The date the notice of initiation of disqualification proceedings and opportunity to explain (NIDPOE) was issued. | [optional]
**nidpoe_url** | Option<**String**> | A link to the NIDPOE letter on the FDA website. | [optional]
**nooh_date** | Option<[**String**](string.md)> | The date the notice of opportunity for hearing (NOOH) was issued. | [optional]
**nooh_url** | Option<**String**> | A link to the NOOH letter on the FDA website. | [optional]
**po_report_date** | Option<[**String**](string.md)> | The date of the Presiding Officer's report. | [optional]
**po_report_url** | Option<**String**> | A link to the Presiding Officer's report on the FDA website. | [optional]
**commissioner_decision_date** | Option<[**String**](string.md)> | The date of the Commissioner's decision. | [optional]
**commissioner_decision_url** | Option<**String**> | A link to the Commissioner's decision on the FDA website. | [optional]
**investigator_person_id** | Option<**String**> | The matched investigator's resolved person key, the id in the web page address (/people/<id>); null when the name did not reach a person. The entry key of the investigators object type. | [optional]
**match_tier** | Option<**String**> | How the listed investigator was matched to a person: curated, high, medium, low (a bare-name match, nothing corroborates it), ambiguous (several candidates, none chosen) or unresolved (no person record found, or a loose name candidate nothing corroborates). | [optional]
**match_basis** | Option<**String**> | Why the tier holds, for example site_city or npi_city for high, name_only for low, multi_uncorroborated or name_only_geo_conflict for ambiguous, no_candidate for unresolved. | [optional]
**source_url** | Option<**String**> | A link to the FDA proceedings page. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



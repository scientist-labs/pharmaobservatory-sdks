# RareDiseaseSummariesRow

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**orpha_code** | Option<**String**> | The ORPHA code of the disease, the digits in the web page address (/rare-diseases/558). The entry key of the rare_diseases object type. | [optional]
**source_key** | Option<**String**> | The summary source. Today always medlineplus_genetics. | [optional]
**source_title** | Option<**String**> | The title of the source page, as the publisher gives it. A page broader than the disease reads as what it is. | [optional]
**source_url** | Option<**String**> | The address of the original page at the publisher. | [optional]
**summary_paragraphs** | Option<**Vec<String>**> | The summary as plain text, one element per paragraph. A line break inside a paragraph (a bulleted list) is a newline. | [optional]
**summary_text** | Option<**String**> | The same paragraphs joined by a blank line. | [optional]
**reviewed_on** | Option<[**String**](string.md)> | The first day of the month the publisher last reviewed the page. | [optional]
**title_matches_disease_name** | Option<**bool**> | True when the page's title or one of its synonyms is the disease's preferred name or an alias. | [optional]
**match_basis** | Option<**String**> | How the page was matched: name_and_code, the name and at least one exact OMIM or UMLS code. A code match without a name match is never served. | [optional]
**source_release** | Option<**String**> | The load of the publisher's file this row was read from. | [optional]
**license_name** | Option<**String**> | The licence of the text. | [optional]
**attribution** | Option<**String**> | The credit every surface that shows the text must carry. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



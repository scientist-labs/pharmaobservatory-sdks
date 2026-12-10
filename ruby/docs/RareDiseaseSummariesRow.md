# PharmaObservatory::RareDiseaseSummariesRow

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **orpha_code** | **String** | The ORPHA code of the disease, the digits in the web page address (/rare-diseases/558). The entry key of the rare_diseases object type. | [optional] |
| **source_key** | **String** | The summary source. Today always medlineplus_genetics. | [optional] |
| **source_title** | **String** | The title of the source page, as the publisher gives it. A page broader than the disease reads as what it is. | [optional] |
| **source_url** | **String** | The address of the original page at the publisher. | [optional] |
| **summary_paragraphs** | **Array&lt;String&gt;** | The summary as plain text, one element per paragraph. A line break inside a paragraph (a bulleted list) is a newline. | [optional] |
| **summary_text** | **String** | The same paragraphs joined by a blank line. | [optional] |
| **reviewed_on** | **Date** | The first day of the month the publisher last reviewed the page. | [optional] |
| **title_matches_disease_name** | **Boolean** | True when the page&#39;s title or one of its synonyms is the disease&#39;s preferred name or an alias. | [optional] |
| **match_basis** | **String** | How the page was matched: name_and_code, the name and at least one exact OMIM or UMLS code. A code match without a name match is never served. | [optional] |
| **source_release** | **String** | The load of the publisher&#39;s file this row was read from. | [optional] |
| **license_name** | **String** | The licence of the text. | [optional] |
| **attribution** | **String** | The credit every surface that shows the text must carry. | [optional] |

## Example

```ruby
require 'pharmaobservatory'

instance = PharmaObservatory::RareDiseaseSummariesRow.new(
  orpha_code: null,
  source_key: null,
  source_title: null,
  source_url: null,
  summary_paragraphs: null,
  summary_text: null,
  reviewed_on: null,
  title_matches_disease_name: null,
  match_basis: null,
  source_release: null,
  license_name: null,
  attribution: null
)
```


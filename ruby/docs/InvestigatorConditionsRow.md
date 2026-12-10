# PharmaObservatory::InvestigatorConditionsRow

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **investigator_person_id** | **String** | The investigator&#39;s resolved person key, the id in the web page address (/people/&lt;id&gt;). The entry key of the investigators object type. | [optional] |
| **investigator_person_name** | **String** | The investigator&#39;s name as the registry filed it, resolved across the person&#39;s merged name fragments. | [optional] |
| **investigator_affiliation** | **String** | The investigator&#39;s affiliation as filed (the most-trialled affiliation across the merged fragments). | [optional] |
| **condition_id** | **String** | The condition&#39;s MeSH descriptor id, the id in the conditions page address (D001943). | [optional] |
| **condition_name** | **String** | The condition&#39;s MeSH name. | [optional] |
| **n_trials** | **Integer** | Distinct trials the person is named on in the condition. | [optional] |
| **n_trials_rated** | **Integer** | Rated trials (computable trial-level accrual rate) the person is named on in the condition; null when the pair has fewer than three. | [optional] |
| **accrual_rate_median** | **Float** | Median trial-level patients per site per month over the person&#39;s rated trials in the condition; null when the pair has fewer than three. | [optional] |
| **benchmark_rate_median** | **Float** | Median trial-level patients per site per month over all rated trials in the condition (all phases and countries, includes the person&#39;s own trials); null when the pair has no row or the benchmark cell is suppressed. | [optional] |
| **benchmark_n_trials** | **Integer** | Rated trials in the condition&#39;s benchmark cell, the N behind benchmark_rate_median. | [optional] |

## Example

```ruby
require 'pharmaobservatory'

instance = PharmaObservatory::InvestigatorConditionsRow.new(
  investigator_person_id: null,
  investigator_person_name: null,
  investigator_affiliation: null,
  condition_id: null,
  condition_name: null,
  n_trials: null,
  n_trials_rated: null,
  accrual_rate_median: null,
  benchmark_rate_median: null,
  benchmark_n_trials: null
)
```


# PharmaObservatory::OrgSiteNetworkCompetitorsRow

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **competitor_kind** | **String** | The competitor kind of the row; always site_network here. The drug-program kind lives in company_competitors. | [optional] |
| **org_id** | **String** | Legal-entity level: the site network the row is about (edgar:..., ror:... or sponsor:...), the entry key for the legal_entities object type. | [optional] |
| **org_name** | **String** | Display name of the site network. | [optional] |
| **competitor_org_id** | **String** | Legal-entity level: the competing site network. | [optional] |
| **competitor_name** | **String** | Display name of the competing site network. | [optional] |
| **competitor_rank** | **Integer** | The competitor&#39;s rank among the site network&#39;s competitors, from 1, by score then shared lead sponsors. | [optional] |
| **competitor_score** | **Float** | site_network_v1 score, 0 to 100, denominated on org_id: 100 times the weighted sum of sponsor_share (0.5), geo_share (0.25) and condition_share (0.25). | [optional] |
| **n_candidates** | **Integer** | Judged site networks with a shared lead sponsor for this org_id, before the top-25 cut. | [optional] |
| **sponsor_share** | **Float** | The share of org_id&#39;s trials since window_start_year, among those with a lead sponsor, whose lead sponsor the competitor also hosted a trial for (0 to 1). | [optional] |
| **geo_share** | **Float** | The share of org_id&#39;s locations in a region (a US state, or a country outside the US) where the competitor also has a location (0 to 1). | [optional] |
| **condition_share** | **Float** | The share of org_id&#39;s trial and MeSH condition term pairs since window_start_year whose term the competitor also has in the window (0 to 1). | [optional] |
| **n_shared_sponsors** | **Integer** | Distinct lead sponsors, rolled to their consolidated organization, that both hosted a trial for since window_start_year. | [optional] |
| **n_shared_us_states** | **Integer** | US states where both have a location. | [optional] |
| **n_shared_countries** | **Integer** | Countries where both have a location, the US included. | [optional] |
| **n_shared_conditions** | **Integer** | Distinct MeSH condition terms both have on trials since window_start_year. | [optional] |
| **top_shared_sponsors** | **Array&lt;String&gt;** | Up to five shared lead sponsors, by the number of org_id&#39;s trials they led, then name. | [optional] |
| **top_shared_regions** | **Array&lt;String&gt;** | Up to five shared regions (US states and countries), by org_id&#39;s locations in them, then name. | [optional] |
| **top_shared_conditions** | **Array&lt;String&gt;** | Up to five shared MeSH condition terms, by the number of org_id&#39;s trials carrying them, then name. | [optional] |
| **competitor_n_site_records** | **Integer** | Site records linked to the competitor, as its organization page shows. | [optional] |
| **competitor_n_places** | **Integer** | Distinct locations (city, state, country) of the competitor, the figure its organization page labels locations. | [optional] |
| **competitor_n_hosted_trials** | **Integer** | Trials the competitor hosts at its sites, all years. | [optional] |
| **competitor_n_recent_trials** | **Integer** | Of those, trials that started since window_start_year. | [optional] |
| **competitor_last_start_year** | **Integer** | The latest start year among the competitor&#39;s hosted trials; null when none is dated. | [optional] |
| **n_subject_recent_trials** | **Integer** | The denominator behind sponsor_share and condition_share: org_id&#39;s hosted trials that started since window_start_year. | [optional] |
| **n_subject_regions** | **Integer** | The regions org_id has locations in (the denominator behind geo_share counts places, not regions; this is the distinct region count). | [optional] |
| **window_start_year** | **Integer** | The first trial start year inside the window (the build year minus five). | [optional] |
| **method_version** | **String** | The score method; changes whenever the formula does. | [optional] |

## Example

```ruby
require 'pharmaobservatory'

instance = PharmaObservatory::OrgSiteNetworkCompetitorsRow.new(
  competitor_kind: null,
  org_id: null,
  org_name: null,
  competitor_org_id: null,
  competitor_name: null,
  competitor_rank: null,
  competitor_score: null,
  n_candidates: null,
  sponsor_share: null,
  geo_share: null,
  condition_share: null,
  n_shared_sponsors: null,
  n_shared_us_states: null,
  n_shared_countries: null,
  n_shared_conditions: null,
  top_shared_sponsors: null,
  top_shared_regions: null,
  top_shared_conditions: null,
  competitor_n_site_records: null,
  competitor_n_places: null,
  competitor_n_hosted_trials: null,
  competitor_n_recent_trials: null,
  competitor_last_start_year: null,
  n_subject_recent_trials: null,
  n_subject_regions: null,
  window_start_year: null,
  method_version: null
)
```


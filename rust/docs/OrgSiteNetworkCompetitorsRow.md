# OrgSiteNetworkCompetitorsRow

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**competitor_kind** | Option<**String**> | The competitor kind of the row; always site_network here. The drug-program kind lives in company_competitors. | [optional]
**org_id** | Option<**String**> | Legal-entity level: the site network the row is about (edgar:..., ror:... or sponsor:...), the entry key for the legal_entities object type. | [optional]
**org_name** | Option<**String**> | Display name of the site network. | [optional]
**competitor_org_id** | Option<**String**> | Legal-entity level: the competing site network. | [optional]
**competitor_name** | Option<**String**> | Display name of the competing site network. | [optional]
**competitor_rank** | Option<**i32**> | The competitor's rank among the site network's competitors, from 1, by score then shared lead sponsors. | [optional]
**competitor_score** | Option<**f64**> | site_network_v1 score, 0 to 100, denominated on org_id: 100 times the weighted sum of sponsor_share (0.5), geo_share (0.25) and condition_share (0.25). | [optional]
**n_candidates** | Option<**i32**> | Judged site networks with a shared lead sponsor for this org_id, before the top-25 cut. | [optional]
**sponsor_share** | Option<**f64**> | The share of org_id's trials since window_start_year, among those with a lead sponsor, whose lead sponsor the competitor also hosted a trial for (0 to 1). | [optional]
**geo_share** | Option<**f64**> | The share of org_id's locations in a region (a US state, or a country outside the US) where the competitor also has a location (0 to 1). | [optional]
**condition_share** | Option<**f64**> | The share of org_id's trial and MeSH condition term pairs since window_start_year whose term the competitor also has in the window (0 to 1). | [optional]
**n_shared_sponsors** | Option<**i32**> | Distinct lead sponsors, rolled to their consolidated organization, that both hosted a trial for since window_start_year. | [optional]
**n_shared_us_states** | Option<**i32**> | US states where both have a location. | [optional]
**n_shared_countries** | Option<**i32**> | Countries where both have a location, the US included. | [optional]
**n_shared_conditions** | Option<**i32**> | Distinct MeSH condition terms both have on trials since window_start_year. | [optional]
**top_shared_sponsors** | Option<**Vec<String>**> | Up to five shared lead sponsors, by the number of org_id's trials they led, then name. | [optional]
**top_shared_regions** | Option<**Vec<String>**> | Up to five shared regions (US states and countries), by org_id's locations in them, then name. | [optional]
**top_shared_conditions** | Option<**Vec<String>**> | Up to five shared MeSH condition terms, by the number of org_id's trials carrying them, then name. | [optional]
**competitor_n_site_records** | Option<**i64**> | Site records linked to the competitor, as its organization page shows. | [optional]
**competitor_n_places** | Option<**i64**> | Distinct locations (city, state, country) of the competitor, the figure its organization page labels locations. | [optional]
**competitor_n_hosted_trials** | Option<**i64**> | Trials the competitor hosts at its sites, all years. | [optional]
**competitor_n_recent_trials** | Option<**i32**> | Of those, trials that started since window_start_year. | [optional]
**competitor_last_start_year** | Option<**i32**> | The latest start year among the competitor's hosted trials; null when none is dated. | [optional]
**n_subject_recent_trials** | Option<**i32**> | The denominator behind sponsor_share and condition_share: org_id's hosted trials that started since window_start_year. | [optional]
**n_subject_regions** | Option<**i32**> | The regions org_id has locations in (the denominator behind geo_share counts places, not regions; this is the distinct region count). | [optional]
**window_start_year** | Option<**i32**> | The first trial start year inside the window (the build year minus five). | [optional]
**method_version** | Option<**String**> | The score method; changes whenever the formula does. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



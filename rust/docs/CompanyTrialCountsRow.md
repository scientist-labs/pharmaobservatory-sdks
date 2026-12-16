# CompanyTrialCountsRow

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**company_id** | Option<**String**> | Company level: the company the row is about; the entry key for the companies object type. | [optional]
**num_trials_all** | Option<**i64**> | ClinicalTrials.gov plus WHO ICTRP trials the company's organizations lead or collaborate on. Null for a caller without the WHO ICTRP licence; see withheld_columns. | [optional]
**num_lead_trials_all** | Option<**i64**> | ClinicalTrials.gov plus WHO ICTRP trials the company's organizations lead. Null for a caller without the WHO ICTRP licence; see withheld_columns. | [optional]
**num_collaborator_trials_all** | Option<**i64**> | ClinicalTrials.gov plus WHO ICTRP trials the company's organizations collaborate on. Null for a caller without the WHO ICTRP licence; see withheld_columns. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



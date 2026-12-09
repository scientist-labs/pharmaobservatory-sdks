# CompaniesRow

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**company_id** | Option<**String**> | The company key (company:<key>). | [optional]
**company_name** | Option<**String**> | The company's display name: a curated common name where one has been chosen (name_basis curated_common_name), else its own legal entity's name where one is known, title-cased when the source spells it fully upper-case (legal forms and a short list of acronyms keep their capitals). | [optional]
**name_basis** | Option<**String**> | Which source supplied the name: gleif_legal_name, edgar_registrant, ror, edgar_current_name, sponsor_display_name or curated_common_name. | [optional]
**registry_name** | Option<**String**> | The registry-derived name of the company, before any curated common name replaced it and as the source spelled it: it differs from company_name where the source spelling is fully upper-case (company_name is title-cased) or a curated common name replaced it. | [optional]
**country** | Option<**String**> | Country of the company's own legal entity, as the source states it. | [optional]
**org_type** | Option<**String**> | The organization type of the company's representative record: Academic, Government, Hospital, Industry, Nonprofit or Other (from the Research Organization Registry (ROR) record or the filing), or the lowercase tags investor and manufacturer that mark a minted adviser or manufacturer record. | [optional]
**org_kinds** | Option<**Vec<String>**> | The roles the company's organizations play (Manufacturer, Sponsor and so on). | [optional]
**primary_role** | Option<**String**> | What the organization does, one value: drug_developer, cro, cdmo, manufacturer, supplier, investor, academic, hospital, government, nonprofit, or unclassified. Chosen by a fixed order over the named roles in roles. | [optional]
**roles** | Option<**Vec<String>**> | Every role a naming source supports (a regulator or registry listing, an observed trial or marketplace record), sorted. Empty when unclassified. | [optional]
**candidate_roles** | Option<**Vec<String>**> | Roles that only an as-filed candidate signal points at (an SEC industry code, a Form D industry group, a marketplace service area), not assigned. Empty when none. | [optional]
**primary_evidence_arm** | Option<**String**> | The source arm that decided primary_role, for example approval_holder or ror_type. Null when unclassified. | [optional]
**primary_evidence_label** | Option<**String**> | The as-filed label of the deciding evidence, for example \"FDA approval holder\". Null when unclassified. | [optional]
**edgar_cik** | Option<**String**> | Central index key (CIK) in EDGAR, the US Securities and Exchange Commission (SEC) filing system, of the representative record, when it files. | [optional]
**edgar_ticker** | Option<**String**> | Exchange ticker of the representative record, when listed. | [optional]
**representative_org_id** | Option<**String**> | Legal-entity level: the organization record the company's page shows. | [optional]
**parent_company_id** | Option<**String**> | The direct owner company (part_of), null for a root. | [optional]
**parent_company_name** | Option<**String**> | Display name of the direct owner company. | [optional]
**part_of_since** | Option<[**String**](string.md)> | Date the ownership link began, when every hop is dated. | [optional]
**part_of_since_precision** | Option<**String**> | Precision of part_of_since (day, month or year). | [optional]
**group_id** | Option<**String**> | Group level: the current ultimate parent company; a root company's group is itself. Current ownership only; dated links are in company_members. | [optional]
**group_name** | Option<**String**> | Display name of the group. | [optional]
**rollup_depth** | Option<**i32**> | Hops from this company to its ultimate parent (0 for a root). | [optional]
**n_legal_entities** | Option<**i64**> | Registered legal entities that are members of the company. | [optional]
**n_member_companies** | Option<**i64**> | Companies folded into this one. | [optional]
**num_lead_trials** | Option<**i64**> | Trials the company's organizations lead. | [optional]
**num_collaborator_trials** | Option<**i64**> | Trials the company's organizations collaborate on. | [optional]
**num_trials** | Option<**i64**> | Trials the company's organizations lead or collaborate on. | [optional]
**total_lead_enrollment** | Option<**i64**> | Planned enrollment across led trials. | [optional]
**num_recent_lead_trials** | Option<**i64**> | Led trials started in the recent window. | [optional]
**activity_score** | Option<**f64**> | Trial activity score (interventional lead trials and enrollment, weighted toward recent). | [optional]
**is_admitted** | Option<**bool**> | True when the company is admitted to the company roster (lead-trial activity, more than one legal entity or a recorded manufacturer role); false rows carry null firmographic, trial-count and activity columns. | [optional]
**has_public_page** | Option<**bool**> | True when the company has a public organization page. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



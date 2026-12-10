# PharmaObservatory::CompaniesRow

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **company_id** | **String** | The company key (company:&lt;key&gt;). | [optional] |
| **company_name** | **String** | The company&#39;s display name: a curated common name where one has been chosen (name_basis curated_common_name), else its own legal entity&#39;s name where one is known, title-cased when the source spells it fully upper-case (legal forms and a short list of acronyms keep their capitals). | [optional] |
| **name_basis** | **String** | Which source supplied the name: gleif_legal_name, edgar_registrant, ror, edgar_current_name, sponsor_display_name or curated_common_name. | [optional] |
| **registry_name** | **String** | The registry-derived name of the company, before any curated common name replaced it and as the source spelled it: it differs from company_name where the source spelling is fully upper-case (company_name is title-cased) or a curated common name replaced it. | [optional] |
| **country** | **String** | Country of the company&#39;s own legal entity, as the source states it. | [optional] |
| **org_type** | **String** | The organization type of the company&#39;s representative record: Academic, Government, Hospital, Industry, Nonprofit or Other (from the Research Organization Registry (ROR) record or the filing), or the lowercase tags investor and manufacturer that mark a minted adviser or manufacturer record. | [optional] |
| **org_kinds** | **Array&lt;String&gt;** | The roles the company&#39;s organizations play (Manufacturer, Sponsor and so on). | [optional] |
| **primary_role** | **String** | What the organization does, one value: drug_developer, cro, cdmo, manufacturer, supplier, investor, academic, hospital, government, nonprofit, or unclassified. Chosen by a fixed order over the named roles in roles. | [optional] |
| **roles** | **Array&lt;String&gt;** | Every role a naming source supports (a regulator or registry listing, an observed trial or marketplace record), sorted. Empty when unclassified. | [optional] |
| **candidate_roles** | **Array&lt;String&gt;** | Roles that only an as-filed candidate signal points at (an SEC industry code, a Form D industry group, a marketplace service area), not assigned. Empty when none. | [optional] |
| **primary_evidence_arm** | **String** | The source arm that decided primary_role, for example approval_holder or ror_type. Null when unclassified. | [optional] |
| **primary_evidence_label** | **String** | The as-filed label of the deciding evidence, for example \&quot;FDA approval holder\&quot;. Null when unclassified. | [optional] |
| **edgar_cik** | **String** | Central index key (CIK) in EDGAR, the US Securities and Exchange Commission (SEC) filing system, of the representative record, when it files. | [optional] |
| **edgar_ticker** | **String** | Exchange ticker of the representative record, when listed. | [optional] |
| **representative_org_id** | **String** | Legal-entity level: the organization record the company&#39;s page shows. | [optional] |
| **parent_company_id** | **String** | The direct owner company (part_of), null for a root. | [optional] |
| **parent_company_name** | **String** | Display name of the direct owner company. | [optional] |
| **part_of_since** | **Date** | Date the ownership link began, when every hop is dated. | [optional] |
| **part_of_since_precision** | **String** | Precision of part_of_since (day, month or year). | [optional] |
| **group_id** | **String** | Group level: the current ultimate parent company; a root company&#39;s group is itself. Current ownership only; dated links are in company_members. | [optional] |
| **group_name** | **String** | Display name of the group. | [optional] |
| **rollup_depth** | **Integer** | Hops from this company to its ultimate parent (0 for a root). | [optional] |
| **n_legal_entities** | **Integer** | Registered legal entities that are members of the company. | [optional] |
| **n_member_companies** | **Integer** | Companies folded into this one. | [optional] |
| **num_lead_trials** | **Integer** | Trials the company&#39;s organizations lead. | [optional] |
| **num_collaborator_trials** | **Integer** | Trials the company&#39;s organizations collaborate on. | [optional] |
| **num_trials** | **Integer** | Trials the company&#39;s organizations lead or collaborate on. | [optional] |
| **total_lead_enrollment** | **Integer** | Planned enrollment across led trials. | [optional] |
| **num_recent_lead_trials** | **Integer** | Led trials started in the recent window. | [optional] |
| **activity_score** | **Float** | Trial activity score (interventional lead trials and enrollment, weighted toward recent). | [optional] |
| **is_admitted** | **Boolean** | True when the company is admitted to the company roster (lead-trial activity, more than one legal entity or a recorded manufacturer role); false rows carry null firmographic, trial-count and activity columns. | [optional] |
| **has_public_page** | **Boolean** | True when the company has a public organization page. | [optional] |

## Example

```ruby
require 'pharmaobservatory'

instance = PharmaObservatory::CompaniesRow.new(
  company_id: null,
  company_name: null,
  name_basis: null,
  registry_name: null,
  country: null,
  org_type: null,
  org_kinds: null,
  primary_role: null,
  roles: null,
  candidate_roles: null,
  primary_evidence_arm: null,
  primary_evidence_label: null,
  edgar_cik: null,
  edgar_ticker: null,
  representative_org_id: null,
  parent_company_id: null,
  parent_company_name: null,
  part_of_since: null,
  part_of_since_precision: null,
  group_id: null,
  group_name: null,
  rollup_depth: null,
  n_legal_entities: null,
  n_member_companies: null,
  num_lead_trials: null,
  num_collaborator_trials: null,
  num_trials: null,
  total_lead_enrollment: null,
  num_recent_lead_trials: null,
  activity_score: null,
  is_admitted: null,
  has_public_page: null
)
```


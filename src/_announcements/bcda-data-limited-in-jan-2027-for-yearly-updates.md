---
layout: announcement
page_title: "BCDA data limited in Jan 2027 for yearly updates"
description: "Requests for current or new BCDA claims data are paused in January 2027 for yearly updates."
show-side-nav: false
in-page-nav: true
lead_paragraph: "Requests for current or new BCDA claims data are paused in January 2027 for yearly updates."
published_date: 2026-12-02
---

## End of year maintenance and countdown to v1/v2 deprecation

### What data will be unavailable in January 2027?

Every January, model teams update attribution lists for the new Performance Year (PY), resulting in limited BCDA data availability. During this time, users won’t be able to receive 2027 claims data from the API. Normal functionality will be restored on a per-model basis as we receive updated attribution. This typically takes one month.

### How can users request PY2026 runout data?

Requests to `/Group/all` and `/Patient` endpoints are disabled while we wait for updated attribution. Though 2027 data will be unavailable, users are still able to request runout data for enrollees attributed to their organization in PY2026:

- Use the `runout` identifier with the `/Group` endpoint.
- Claims with a service date in 2027 will be excluded. Data returned will have a service date no later than December 31, 2026.
- Use the [_since parameter]({{ '/api-documentation/filter-claims-data#the-_since-parameter' | relative_url }}) with the `runout` identifier to return data updated since your last runout request.

#### Example requests and outcomes using BCDA in January 2027

**Incorrect:** Request to `/Group` endpoint using the `all` identifier

- Request: `GET /api/v3/Group/all/$export`
- Response: `404 Not Found` and an OperationOutcome error

**Correct:** Request to `/Group` endpoint using the `runout` identifier

- Request: `GET /api/v3/Group/runout/$export`
- Response: `202 Accepted`
  - Content-Location header sent with the job location
  - Content-Location: `/api/v3/jobs/{job_id}`

Review more [v3 runout examples]({{ '/api-documentation/filter-claims-data#the-runout-identifier' | relative_url }}) (or [v2 equivalents]({{ '/v2/api-documentation/filter-claims-data#the-runout-identifier' | relative_url }})).

### How will users know when data is available again?

We’ll update the [BCDA Google Group](https://groups.google.com/g/bc-api) when attribution updates are complete for each model. At that point, users can resume using the `all` identifier to request data, including 2027 claims, with the `/Group` and `/Patient` endpoints as usual.

### Now is a great time to migrate to v3

As [announced previously]({{ '/about/introducing-v3' | relative_url }}), BCDA v1 and v2 will be deprecated July 30, 2027. BCDA v3 introduces more frequent updates, easier claims tracking, enhanced filtering and mapping, and improved conformity with HL7® FHIR standards. The period of limited data availability in January presents a great opportunity for users to prepare for your migration to v3. Review [How to Migrate to v3]({{ '/api-documentation/how-to-migrate-v3' | relative_url }}) for links to the [v3 Data Dictionary]({{ '/assets/downloads/BCDA_v3_Data_Dictionary.xlsx' | relative_url }}), information on reformatting requests and URLs, an introduction to the new `_typeFilter` parameter, and tips on mapping claims and variables between versions.

### Need help?

Keep an eye on the [BCDA Google Group](https://groups.google.com/g/bc-api) for updates about PY2027 data availability or to ask questions of our team. You can also reach us by email at [bcapi@cms.hhs.gov](mailto:bcapi@cms.hhs.gov).

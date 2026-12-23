# Sections

Sections (midspan points) on a connection.

> **Note:** Creating a section with `make_midpoint: true` will **overwrite an
> existing midpoint section, deleting all of its data.**

`make_midpoint` and explicit `latitude`/`longitude` are alternative ways to place
a section — see [Complex & codependent parameters](../concepts/complex-parameters.md#creating-a-section-make_midpoint-vs-explicit-coordinates).

<!-- BEGIN GENERATED: Sections -->
<!-- Do not edit by hand. Generated from ../openapi.yaml by `npm run docs:gen:md`. -->

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | [`/jobs/{job_id}/connections/{connection_id}/sections`](#get-all-sections-on-a-connection) | Get all sections on a connection |
| `POST` | [`/jobs/{job_id}/connections/{connection_id}/sections`](#create-a-section) | Create a section |
| `GET` | [`/jobs/{job_id}/connections/{connection_id}/sections/{section_id}`](#get-a-section) | Get a section |
| `POST` | [`/jobs/{job_id}/connections/{connection_id}/sections/{section_id}`](#update-a-section) | Update a section |
| `DELETE` | [`/jobs/{job_id}/connections/{connection_id}/sections/{section_id}`](#delete-a-section) | Delete a section |
| `POST` | [`/jobs/{job_id}/connections/{connection_id}/sections/{section_id}/photos`](#upload-a-photo-to-a-section) | Upload a photo to a section |

### Get all sections on a connection

```sh
GET https://katapultpro.com/api/v3/jobs/{job_id}/connections/{connection_id}/sections
```

Path parameters:

| Parameter | Type | Description |
| --- | --- | --- |
| `job_id` | string | Id of the job. |
| `connection_id` | string | Id of the connection. |

Query parameters:

| Parameter | Type | Description |
| --- | --- | --- |
| `include_mr_directives` | `true` \| `false` | If `"true"`, adds an `mr_directives` object to each returned node or section with a single combined make ready summary string (`{ "make_ready_notes": "..." }`). Mutually exclusive with `include_mr_directives_by_company` — sending both `"true"` returns `invalid_request`. See [Make ready directives](../concepts/complex-parameters.md#make-ready-directives). Note that including `include_mr_directives=true` may make the call very expensive. |
| `include_mr_directives_by_company` | `true` \| `false` | If `"true"`, adds an `mr_directives` object keyed by company name: make ready notes bucketed per company (notes with no company under `Unassigned`), plus a `proposed_attachment` key for proposed-attachment notes when any apply. Mutually exclusive with `include_mr_directives`. See [Make ready directives](../concepts/complex-parameters.md#make-ready-directives). Note that including `include_mr_directives_by_company=true` may make the call very expensive. |

### Create a section

```sh
POST https://katapultpro.com/api/v3/jobs/{job_id}/connections/{connection_id}/sections
```

Path parameters:

| Parameter | Type | Description |
| --- | --- | --- |
| `job_id` | string | Id of the job. |
| `connection_id` | string | Id of the connection. |

Body fields:

| Field | Type | Required | Description |
| --- | --- | :---: | --- |
| `make_midpoint` | boolean |  | If true, creates the section at the connection's midpoint. **Overwrites an existing midpoint section, deleting its data.** |
| `latitude` | number |  | Latitude of the section in decimal degrees. |
| `longitude` | number |  | Longitude of the section in decimal degrees. |
| `attributes` | object (entity attribute list) |  | Entity attribute list: maps each attribute name to its instance ids and values. Set an attribute or instance to `null` to remove it. See [Working with attributes](../concepts/attributes.md). |
| `add_attributes` | object (flat map) |  | Flat map of attribute name to value; the API generates instance ids for you. See [Working with attributes](../concepts/attributes.md). |

### Get a section

```sh
GET https://katapultpro.com/api/v3/jobs/{job_id}/connections/{connection_id}/sections/{section_id}
```

Path parameters:

| Parameter | Type | Description |
| --- | --- | --- |
| `job_id` | string | Id of the job. |
| `connection_id` | string | Id of the connection. |
| `section_id` | string | Id of the section. |

Query parameters:

| Parameter | Type | Description |
| --- | --- | --- |
| `include_mr_directives` | `true` \| `false` | If `"true"`, adds an `mr_directives` object to each returned node or section with a single combined make ready summary string (`{ "make_ready_notes": "..." }`). Mutually exclusive with `include_mr_directives_by_company` — sending both `"true"` returns `invalid_request`. See [Make ready directives](../concepts/complex-parameters.md#make-ready-directives). Note that including `include_mr_directives=true` may make the call very expensive. |
| `include_mr_directives_by_company` | `true` \| `false` | If `"true"`, adds an `mr_directives` object keyed by company name: make ready notes bucketed per company (notes with no company under `Unassigned`), plus a `proposed_attachment` key for proposed-attachment notes when any apply. Mutually exclusive with `include_mr_directives`. See [Make ready directives](../concepts/complex-parameters.md#make-ready-directives). Note that including `include_mr_directives_by_company=true` may make the call very expensive. |

### Update a section

```sh
POST https://katapultpro.com/api/v3/jobs/{job_id}/connections/{connection_id}/sections/{section_id}
```

Path parameters:

| Parameter | Type | Description |
| --- | --- | --- |
| `job_id` | string | Id of the job. |
| `connection_id` | string | Id of the connection. |
| `section_id` | string | Id of the section. |

Query parameters:

| Parameter | Type | Description |
| --- | --- | --- |
| `onlyIfExists` | `true` \| `false` | If `"true"`, the resource is only updated if it exists (no creation). |

Body fields:

| Field | Type | Required | Description |
| --- | --- | :---: | --- |
| `latitude` | number |  | Latitude of the section in decimal degrees. |
| `longitude` | number |  | Longitude of the section in decimal degrees. |
| `attributes` | object (entity attribute list) |  | Entity attribute list: maps each attribute name to its instance ids and values. Set an attribute or instance to `null` to remove it. See [Working with attributes](../concepts/attributes.md). |
| `add_attributes` | object (flat map) |  | Flat map of attribute name to value; the API generates instance ids for you. See [Working with attributes](../concepts/attributes.md). |
| `remove_attributes` | array<string> |  | List of attribute names to remove; all instances of each are removed. See [Working with attributes](../concepts/attributes.md). |

### Delete a section

```sh
DELETE https://katapultpro.com/api/v3/jobs/{job_id}/connections/{connection_id}/sections/{section_id}
```

Path parameters:

| Parameter | Type | Description |
| --- | --- | --- |
| `job_id` | string | Id of the job. |
| `connection_id` | string | Id of the connection. |
| `section_id` | string | Id of the section. |

**Cost guidance:** Deleting a section from a job with many photos can be expensive.

### Upload a photo to a section

```sh
POST https://katapultpro.com/api/v3/jobs/{job_id}/connections/{connection_id}/sections/{section_id}/photos
```

Uploads a JPEG and associates it to the specified section.

Path parameters:

| Parameter | Type | Description |
| --- | --- | --- |
| `job_id` | string | Id of the job. |
| `connection_id` | string | Id of the connection. |
| `section_id` | string | Id of the section. |

Query parameters:

| Parameter | Type | Description |
| --- | --- | --- |
| `association_value` | `true` \| `main` | How to associate the uploaded photo. Defaults to `true`. |

Request body: raw `image/jpeg` bytes.

<!-- END GENERATED: Sections -->

## Make ready directives

`GET /jobs/{job_id}/connections/{connection_id}/sections` and
`GET /jobs/{job_id}/connections/{connection_id}/sections/{section_id}` can attach
computed make ready directives to each section via two mutually exclusive query
parameters:

- `include_mr_directives=true` — adds `mr_directives` as a single combined
  summary: `{ "make_ready_notes": "..." }`.
- `include_mr_directives_by_company=true` — adds `mr_directives` keyed by company
  name (unassigned notes under `Unassigned`, proposed-attachment notes under
  `proposed_attachment`).

Send only one; sending both returns `400 invalid_request`. Sending neither omits
the field. Full details, response shapes, and examples:
[Make ready directives](../concepts/complex-parameters.md#make-ready-directives).

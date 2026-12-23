# Connections

Connections (spans) between nodes.

<!-- BEGIN GENERATED: Connections -->
<!-- Do not edit by hand. Generated from ../openapi.yaml by `npm run docs:gen:md`. -->

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | [`/jobs/{job_id}/connections`](#get-all-connections) | Get all connections |
| `POST` | [`/jobs/{job_id}/connections`](#create-a-connection) | Create a connection |
| `GET` | [`/jobs/{job_id}/connections/{connection_id}`](#get-a-connection) | Get a connection |
| `POST` | [`/jobs/{job_id}/connections/{connection_id}`](#update-a-connection) | Update a connection |
| `DELETE` | [`/jobs/{job_id}/connections/{connection_id}`](#delete-a-connection) | Delete a connection |

### Get all connections

```sh
GET https://katapultpro.com/api/v3/jobs/{job_id}/connections
```

Gets all connections (and their sections) in the job.

Path parameters:

| Parameter | Type | Description |
| --- | --- | --- |
| `job_id` | string | Id of the job. |

Query parameters:

| Parameter | Type | Description |
| --- | --- | --- |
| `includeLength` | `true` \| `false` | If `"true"`, include `connection_length` in feet on each returned connection. The length follows the connection's breakpoints, if any. Omit the parameter or pass `"false"` to leave the field out. |

**Cost guidance:** Omit `includeLength` unless you need lengths. If you only need one connection and know its ID, fetch it directly.

### Create a connection

```sh
POST https://katapultpro.com/api/v3/jobs/{job_id}/connections
```

Path parameters:

| Parameter | Type | Description |
| --- | --- | --- |
| `job_id` | string | Id of the job. |

Body fields:

| Field | Type | Required | Description |
| --- | --- | :---: | --- |
| `node_id_1` | string | ✓ | Id of the first node the connection joins. |
| `node_id_2` | string | ✓ | Id of the second node the connection joins. |
| `attributes` | object (entity attribute list) |  | Entity attribute list: maps each attribute name to its instance ids and values. Set an attribute or instance to `null` to remove it. See [Working with attributes](../concepts/attributes.md). |
| `add_attributes` | object (flat map) |  | Flat map of attribute name to value; the API generates instance ids for you. See [Working with attributes](../concepts/attributes.md). |
| `breakpoints` | array of [lat, lon] |  | Optional polyline geometry: array of [latitude, longitude] pairs. Omit or [] for none. |

### Get a connection

```sh
GET https://katapultpro.com/api/v3/jobs/{job_id}/connections/{connection_id}
```

Gets the connection and its sections. Pass `include_mr_directives` or `include_mr_directives_by_company` to add `mr_directives` to each section.

Path parameters:

| Parameter | Type | Description |
| --- | --- | --- |
| `job_id` | string | Id of the job. |
| `connection_id` | string | Id of the connection. |

Query parameters:

| Parameter | Type | Description |
| --- | --- | --- |
| `includeLength` | `true` \| `false` | If `"true"`, include `connection_length` in feet on each returned connection. The length follows the connection's breakpoints, if any. Omit the parameter or pass `"false"` to leave the field out. |
| `include_mr_directives` | `true` \| `false` | If `"true"`, adds an `mr_directives` object to each returned node or section with a single combined make ready summary string (`{ "make_ready_notes": "..." }`). Mutually exclusive with `include_mr_directives_by_company` — sending both `"true"` returns `invalid_request`. See [Make ready directives](../concepts/complex-parameters.md#make-ready-directives). Note that including `include_mr_directives=true` may make the call very expensive. |
| `include_mr_directives_by_company` | `true` \| `false` | If `"true"`, adds an `mr_directives` object keyed by company name: make ready notes bucketed per company (notes with no company under `Unassigned`), plus a `proposed_attachment` key for proposed-attachment notes when any apply. Mutually exclusive with `include_mr_directives`. See [Make ready directives](../concepts/complex-parameters.md#make-ready-directives). Note that including `include_mr_directives_by_company=true` may make the call very expensive. |

### Update a connection

```sh
POST https://katapultpro.com/api/v3/jobs/{job_id}/connections/{connection_id}
```

Path parameters:

| Parameter | Type | Description |
| --- | --- | --- |
| `job_id` | string | Id of the job. |
| `connection_id` | string | Id of the connection. |

Query parameters:

| Parameter | Type | Description |
| --- | --- | --- |
| `onlyIfExists` | `true` \| `false` | If `"true"`, the resource is only updated if it exists (no creation). |

Body fields:

| Field | Type | Required | Description |
| --- | --- | :---: | --- |
| `node_id_1` | string |  | Id of the first node the connection joins. |
| `node_id_2` | string |  | Id of the second node the connection joins. |
| `attributes` | object (entity attribute list) |  | Entity attribute list: maps each attribute name to its instance ids and values. Set an attribute or instance to `null` to remove it. See [Working with attributes](../concepts/attributes.md). |
| `add_attributes` | object (flat map) |  | Flat map of attribute name to value; the API generates instance ids for you. See [Working with attributes](../concepts/attributes.md). |
| `remove_attributes` | array<string> |  | List of attribute names to remove; all instances of each are removed. See [Working with attributes](../concepts/attributes.md). |
| `breakpoints` | array of [lat, lon] |  | Polyline geometry: array of [latitude, longitude] pairs. Send null or [] to clear; omit to leave unchanged. |

### Delete a connection

```sh
DELETE https://katapultpro.com/api/v3/jobs/{job_id}/connections/{connection_id}
```

Deletes the connection and all of its sections.

Path parameters:

| Parameter | Type | Description |
| --- | --- | --- |
| `job_id` | string | Id of the job. |
| `connection_id` | string | Id of the connection. |

**Cost guidance:** Deleting a connection from a job with many photos can be expensive.

<!-- END GENERATED: Connections -->

## Breakpoints

`breakpoints` define a connection's polyline geometry — the intermediate
vertices the span routes through, in addition to its two endpoint nodes. It is
an array of `[latitude, longitude]` pairs:

```json
{
  "node_id_1": "-Node1...",
  "node_id_2": "-Node2...",
  "breakpoints": [[40.585, -105.084], [40.586, -105.082]]
}
```

Each pair must be two finite numbers, with latitude in `[-90, 90]` and longitude
in `[-180, 180]`. An invalid pair (wrong length, non-number, or out of range)
fails the request with [`invalid_field`](../concepts/responses-and-errors.md)
for `breakpoints`.

Create vs. update semantics:

- **Create** (`POST .../connections`): omitting `breakpoints` or sending `[]`
  creates the connection with no breakpoints.
- **Update** (`POST .../connections/{connection_id}`): sending `null` or `[]`
  **clears** existing breakpoints; **omitting `breakpoints` leaves them
  unchanged**. Moving a connection (changing `node_id_1`/`node_id_2`) preserves
  its breakpoints.

A connection that has breakpoints returns them on `GET`.

## Make ready directives

`GET /jobs/{job_id}/connections/{connection_id}` can attach computed make ready
directives to each section in the connection's `sections` map, so you don't need
a separate call per section. It uses the same two mutually exclusive query
parameters as the section endpoints:

- `include_mr_directives=true` — adds `mr_directives` to each section as a single
  combined summary: `{ "make_ready_notes": "..." }`.
- `include_mr_directives_by_company=true` — adds `mr_directives` to each section
  keyed by company name (unassigned notes under `Unassigned`, proposed-attachment
  notes under `proposed_attachment`).

Send only one; sending both returns `400 invalid_request`. Sending neither omits
the field. Full details, response shapes, and examples:
[Make ready directives](../concepts/complex-parameters.md#make-ready-directives).

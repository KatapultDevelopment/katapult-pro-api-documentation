# Photos

Photo records, uploads, signed URLs, and associations.

The photo `GET` endpoints return photo **records** (metadata), not image bytes.
To download the image, call [`GET /jobs/{job_id}/photos/{photo_id}/url`](#get-a-photo-download-url)
for a signed URL (valid for 7 days). Uploads must be `image/jpeg`.

The `associate` endpoint has codependent body fields (target a node **or** a
section; accepted `association_value`s) — see
[Complex & codependent parameters](../concepts/complex-parameters.md#associating-a-photo-node-vs-section-vs-unassociate).

<!-- BEGIN GENERATED: Photos -->
<!-- Do not edit by hand. Generated from ../openapi.yaml by `npm run docs:gen:md`. -->

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | [`/jobs/{job_id}/photos`](#get-all-photos) | Get all photos |
| `POST` | [`/jobs/{job_id}/photos`](#upload-a-photo) | Upload a photo |
| `GET` | [`/jobs/{job_id}/photos/{photo_id}`](#get-a-photo) | Get a photo |
| `GET` | [`/jobs/{job_id}/photos/{photo_id}/url`](#get-a-photo-download-url) | Get a photo download URL |
| `POST` | [`/jobs/{job_id}/photos/{photo_id}/associate`](#associate-a-photo-to-an-item) | Associate a photo to an item |

### Get all photos

```sh
GET https://katapultpro.com/api/v3/jobs/{job_id}/photos
```

Path parameters:

| Parameter | Type | Description |
| --- | --- | --- |
| `job_id` | string | Id of the job. |

**Cost guidance:** If you only need one photo record and know its ID, fetch it directly instead of listing all photos.

### Upload a photo

```sh
POST https://katapultpro.com/api/v3/jobs/{job_id}/photos
```

Uploads a JPEG to the job (without associating it to an item).

Path parameters:

| Parameter | Type | Description |
| --- | --- | --- |
| `job_id` | string | Id of the job. |

Request body: raw `image/jpeg` bytes.

### Get a photo

```sh
GET https://katapultpro.com/api/v3/jobs/{job_id}/photos/{photo_id}
```

Gets the photo record (metadata, not the image bytes — use the `/url` endpoint for a download link).

Path parameters:

| Parameter | Type | Description |
| --- | --- | --- |
| `job_id` | string | Id of the job. |
| `photo_id` | string | Id of the photo. |

### Get a photo download URL

```sh
GET https://katapultpro.com/api/v3/jobs/{job_id}/photos/{photo_id}/url
```

Returns a signed URL for downloading the photo image. The URL expires 7 days after it is generated.

Path parameters:

| Parameter | Type | Description |
| --- | --- | --- |
| `job_id` | string | Id of the job. |
| `photo_id` | string | Id of the photo. |

Query parameters:

| Parameter | Type | Description |
| --- | --- | --- |
| `file_size` | string | Image size variant. Defaults to `full`. |
| `file_type` | string | Image file type. Defaults to `webp`. |

**Cost guidance:** Requesting a full-size file costs more than requesting a smaller variant. For a low-cost request, choose a smaller available `file_size` when it meets your needs. Reuse an unexpired URL when appropriate instead of requesting a new one.

### Associate a photo to an item

```sh
POST https://katapultpro.com/api/v3/jobs/{job_id}/photos/{photo_id}/associate
```

Associates the photo to (or unassociates it from) a node or a section. Provide `node_id` for a node, or both `connection_id` and `section_id` for a section. Set `association_value` to `null` to unassociate.

Path parameters:

| Parameter | Type | Description |
| --- | --- | --- |
| `job_id` | string | Id of the job. |
| `photo_id` | string | Id of the photo. |

Body fields:

| Field | Type | Required | Description |
| --- | --- | :---: | --- |
| `node_id` | string |  | Id of the node (omit `connection_id`/`section_id`). |
| `connection_id` | string |  | Connection the section is on (with `section_id`). |
| `section_id` | string |  | Id of the section (with `connection_id`). |
| `association_value` | `main` \| `true` \| null | ✓ | `'main'`, `true`, or `null` (to unassociate). Note: `false` is not accepted. |

**Cost guidance:** For an already-associated photo, changing its target with `node_id` or with both `connection_id` and `section_id` can be expensive. Removing its association with `association_value: null` can also be expensive.

<!-- END GENERATED: Photos -->

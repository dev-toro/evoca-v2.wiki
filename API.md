### URL Structure

* **Level 0**
  * `/admin/`
  * `/api-auth/`
  * `/api-token-auth/`
* **Level 1 {API}**
  * `/api/v1/`
  * `/api/v1/channel/`
  * `/api/v1/channel/{channel_pk}/`
  * `/api/v1/ojovozrecord/`
  * `/api/v1/ojovozrecord/{ojovozrecord_pk}/`
* **Level 2 {API}**
  * `/api/v1/channel/{channel_pk}/records/`
  * `/api/v1/channel/{channel_pk}/records/{record_pk}/`

**NOTE:** Evoca v2 API supports both Token and User authentication
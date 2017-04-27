### URL Structure

* **Level 1**
  * `^admin/`
  * `^api-auth/`
  * `^api-token-auth/`
  * `^api/v1/ ^channel/$ [name='channel-list']`
  * `^api/v1/ ^channel\.(?P<format>[a-z0-9]+)/?$ [name='channel-list']`
  * `^api/v1/ ^channel/(?P<pk>[^/.]+)/$ [name='channel-detail']`
  * `^api/v1/ ^channel/(?P<pk>[^/.]+)\.(?P<format>[a-z0-9]+)/?$ [name='channel-detail']`
  * `^api/v1/ ^ojovozrecord/$ [name='ojovozrecord-list']`
  * `^api/v1/ ^ojovozrecord\.(?P<format>[a-z0-9]+)/?$ [name='ojovozrecord-list']`
  * `^api/v1/ ^ojovozrecord/(?P<pk>[^/.]+)/$ [name='ojovozrecord-detail']`
  * `^api/v1/ ^ojovozrecord/(?P<pk>[^/.]+)\.(?P<format>[a-z0-9]+)/?$ [name='ojovozrecord-detail']`
* **Level 2**
  * `^api/v1/ ^$ [name='api-root']`
  * `^api/v1/ ^\.(?P<format>[a-z0-9]+)/?$ [name='api-root']`
  * `^api/v1/ ^channel/(?P<channel_pk>[^/.]+)/records/$ [name='records-list']`
  * `^api/v1/ ^channel/(?P<channel_pk>[^/.]+)/records/(?P<pk>[^/.]+)/$ [name='records-detail']`

**NOTE:** Evoca v2 API supports both Token and User authentication
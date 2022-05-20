# Welcome to the ss22-ros2-perception wiki!

## Process flow

**multimodal_object_recognition** node

* on_configure()
  * `image_sub_` and `cloud_sub_ `starts subscribing to the respective topics.
  * `msg_sync_` is initialized, but callback is not registered.
* on_activate()
  * `msg_sync_` callback is registered, and the data is synchronized from subscribers and sent to further processing.
* on_deactivate()
  * `image_sub_` and `cloud_sub_` are unsubscribed.
  * `msg_sync_` is reset.


**lifecycle_controller** node




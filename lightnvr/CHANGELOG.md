# Changelog

## 0.52.0

- Update to upstream LightNVR 0.52.0.

## 0.51.3

- Update to upstream LightNVR 0.51.3.

## 0.51.2

- Update to upstream LightNVR 0.51.2.

## 0.51.1

- Update to upstream LightNVR 0.51.1.

## 0.47.2

- Update to upstream LightNVR 0.47.2.

## 0.46.3

- Update to upstream LightNVR 0.46.3.

## 0.46.1

- Update to upstream LightNVR 0.46.1.

## 0.46.0

- Update to upstream LightNVR 0.46.0.

## 0.45.1

- Update to upstream LightNVR 0.45.1.

## 0.45.0.1

- Fix installation and startup with upstream non-root images (LightNVR #688).
- Prepare Home Assistant storage as root, then run LightNVR and go2rtc as UID/GID 10001.
- Preserve existing storage paths and migrate ownership without changing credential modes.
- Fix healthchecks when using a custom web port.

## 0.45.0

- Update to upstream LightNVR 0.45.0.

## 0.44.3

- Update to upstream LightNVR 0.44.3.

## 0.44.1

- Update to upstream LightNVR 0.44.1.

## 0.44.0

- Update to upstream LightNVR 0.44.0.

## 0.43.4

- Update to upstream LightNVR 0.43.4.

## 0.43.3

- Update to upstream LightNVR 0.43.3.

## 0.43.2

- Update to upstream LightNVR 0.43.2.

## 0.42.13

- Update to upstream LightNVR 0.42.13.

## 0.42.10

- Update to upstream LightNVR 0.42.10.

## 0.42.9

- Update to upstream LightNVR 0.42.9.

## 0.42.8

- Update to upstream LightNVR 0.42.8.

## 0.42.4

- Update to upstream LightNVR 0.42.4.

## 0.42.3

- Update to upstream LightNVR 0.42.3.

## 0.42.1

- Update to upstream LightNVR 0.42.1.

## 0.41.18

- Update to upstream LightNVR 0.41.18.

## 0.41.17

- Update to upstream LightNVR 0.41.17.

## 0.41.16

- Update to upstream LightNVR 0.41.16.

## 0.41.13

- Update to upstream LightNVR 0.41.13.

## 0.41.12

- Update to upstream LightNVR 0.41.12.

## 0.41.11

- Update to upstream LightNVR 0.41.11.

## 0.41.8

- Update to upstream LightNVR 0.41.8.

## 0.41.6

- Update to upstream LightNVR 0.41.6.

## 0.41.4

- Update to upstream LightNVR 0.41.4.

## 0.41.3

- Update to upstream LightNVR 0.41.3.

## 0.41.2

- Update to upstream LightNVR 0.41.2.

## 0.41.1

- Update to upstream LightNVR 0.41.1.

## 0.41.0

- Update to upstream LightNVR 0.41.0.

## 0.40.7

- Update to upstream LightNVR 0.40.7.

## 0.40.2

- Update to upstream LightNVR 0.40.2.

## 0.40.0

- Update to upstream LightNVR 0.40.0.

## 0.39.2

- Update to upstream LightNVR 0.39.2.

## 0.38.2

- Update to upstream LightNVR 0.38.2.

## 0.37.2

- Update to upstream LightNVR 0.37.2.

## 0.37.1

- Update to upstream LightNVR 0.37.1.

## 0.36.7

- Update to upstream LightNVR 0.36.7.

## 0.36.6

- Update to upstream LightNVR 0.36.6.

## 0.36.5

- Update to upstream LightNVR 0.36.5.

## 0.36.4

- Update to upstream LightNVR 0.36.4.

## 0.36.3

- Initial Home Assistant add-on release.
- Wraps `ghcr.io/opensensor/lightnvr:0.36.3` (amd64 / aarch64 / armv7).
- Host networking for ONVIF discovery and WebRTC live view.
- Web UI on a non-standard default port (`7800`) to avoid host conflicts;
  configurable via the `web_port` option.
- Config + database persisted under the add-on `/data` (included in HA backups);
  recordings stored under `/media/lightnvr/recordings` (excluded from backups).
- Options: `web_port`, `max_streams`, `go2rtc_config_persist`, `onvif_network`,
  `timezone`.

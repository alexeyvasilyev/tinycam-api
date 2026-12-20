# tinyCam app web server API
This is official documentation of the REST API provided by <a href="https://tinycammonitor.com/">tinyCam Monitor PRO</a> web server - Android app for video surveillance.
tinyCam web server uses API which is partially compatible with <a href="https://www.axis.com/vapix-library">Axis IP cameras</a>. You can use any IP camera viewer software to view tinyCam server remotely.

## Authentication
tinyCam supports three types of authentication:
### 1. <a href="https://en.wikipedia.org/wiki/Basic_access_authentication">Basic authentication</a> (legacy)

Example:
```
https://admin:mypassword@192.168.0.3:8083/axis-cgi/mjpg/video.cgi
```


### 2. Providing credentials as parameters

GET parameters `user=<string>&pwd=<string>`

* `user` (optional) - username,
* `pwd` (optional) - password.

Use it when there is no way to use basic authentication (e.g. for home automation).

Example:
```
https://192.168.0.3:8083/axis-cgi/mjpg/video.cgi?user=admin&pwd=mypassword
```


### 3. <b>Token based authentication</b> (recommended to use)
Access: guest, admin

GET `/api/v1/login?user=<string>&pwd=<string>`

Example:
```
https://192.168.0.3:8083/api/v1/login?user=admin&pwd=mypassword
```

JSON payload:
```
{
	"data": {
		"token": "d6bdc406225bf6bb6ecf720e97e8927acfe52022",
		"access": "admin"
	}
}
```

For subsequent requests, add `token` with token value returned in the login response.

Example:
```
https://192.168.0.3:8083/axis-cgi/mjpg/video.cgi?token=d6bdc406225bf6bb6ecf720e97e8927acfe52022
```

## Logout
Access: guest, admin

GET `/api/v1/logout?token=<string>`

Deletes authentication token.

Example:
```
https://192.168.0.3:8083/api/v1/logout?token=d6bdc406225bf6bb6ecf720e97e8927acfe52022
```

## Get camera list
Access: guest, admin

GET `/api/v1/get_cam_list?token=<string>`

Example:
```
https://192.168.0.3:8083/api/v1/get_cam_list?token=d6bdc406225bf6bb6ecf720e97e8927acfe52022
```

JSON payload:
```
{
	"data": [{
		"name": "Front yard",
		"enabled": true,
		"id": 182399567,
		"tags": ["Home", "Garage"],
		"ptzCapabilities": 230911,
		"audioListening": true,
		"recordingWeb": false,
		"recording": false,
		"cloudAccess": false,
		"smbAccess": true
	}, {
		"name": "Doorbell",
		"enabled": true,
		"id": 1455317736,
		"tags": [],
		"ptzCapabilities": 32768,
		"audioListening": true,
		"recordingWeb": true,
		"recording": true,
		"cloudAccess": true,
		"smbAccess": true
	}]
}
```

* `smbAccess` - SMB service is set up in the app, so events can be requested with `type=smb`. Same for all cameras.
* `tags` - camera tags (empty array if camera has no tags). Camera can have several tags.

Fields `ptzCapabilities`, `audioListening`, `recordingWeb` and `recording` are returned for admin only.
* `recordingWeb` - recording started via `/api/v1/start_recording`.
* `recording` - camera is being recorded at the moment for any reason (recording started in the app or via web server, recording on motion).


## Get camera event list
Access: guest, admin

GET `/api/v1/get_cam_event_list?token=<string>&cameraId=<number>&tag=<string>&endtime=<number>&count=<number>&type=<string>&filter=<string>`
* `cameraId` (optional) - camera ID returned by `/api/v1/get_cam_list` request. If empty, events from all enabled cameras (or cameras of `tag`) returned.
* `tag` (optional) - tag name (`type=local` and `type=smb` only, used when `cameraId` is empty). Returns events from enabled cameras having this tag.
* `endtime` (optional) - time (Unix timestamp in milliseconds) from which events should be returned
* `count` (optional) - max number of events to get
* `type` (optional) - `local` (default), `smb` or `cloud` events. `smb` - recordings stored on SMB server set up in App Settings - SMB service (see `smbAccess` in `/api/v1/get_cam_list`).
* `filter` (optional) - can be `pin`, `face`, `person`, `vehicle`, `pet`, `motion`, or `audio`. If empty, all events returned. Continuous recordings are returned if they have at least one motion event of this type.

List is returned in descending order (new events first).

Example:
```
 https://192.168.0.3/api/v1/get_cam_event_list?token=d6bdc406225bf6bb6ecf720e97e8927acfe52022&cameraId=182399567&endtime=1601381164000&count=15&type=local&filter=person
```

JSON payload:
```
{
	"data": [{
		"cameraId": 182399567,
		"time": 1601381164000,
		"duration": 120000,
		"motion": "person",
		"video": "\/api\/v1\/get_file?file=\/Front%20yard\/2020-09-29%2015.06.04%20120sec%20person.mp4",
		"image": "\/api\/v1\/get_file?file=\/Front%20yard\/2020-09-29%2015.06.04%20120sec%20person.mp4.jpg"
	}, {
		"cameraId": 182399567,
		"time": 1601380363000,
		"duration": 58000,
		"motion": "person",
		"video": "\/api\/v1\/get_file?file=\/Front%20yard\/2020-09-29%2014.52.43%2058sec%20person.mp4",
		"image": "\/api\/v1\/get_file?file=\/Front%20yard\/2020-09-29%2014.52.43%2058sec%20person.mp4.jpg"
	}, {
		"cameraId": 182399567,
		"time": 1601379016000,
		"duration": 54000,
		"motion": "person",
		"video": "\/api\/v1\/get_file?file=\/Front%20yard\/2020-09-29%2014.30.16%2054sec%20person.mp4",
		"image": "\/api\/v1\/get_file?file=\/Front%20yard\/2020-09-29%2014.30.16%2054sec%20person.mp4.jpg"
	}]
}
```

* `cameraId` - camera ID of the event (`type=local` and `type=smb` only). Useful when events of all cameras are requested.

Continuous (24/7) recordings made in Background mode with enabled motion detection have additional `events` array (`type=local` and `type=smb` only):
```
{
	"data": [{
		"cameraId": 182399567,
		"time": 1601381164000,
		"duration": 300000,
		"motion": "person",
		"video": "\/api\/v1\/get_file?file=\/Front%20yard\/2020-09-29%2015.06.04%20300sec%20person.mp4",
		"image": "\/api\/v1\/get_file?file=\/Front%20yard\/2020-09-29%2015.06.04%20300sec%20person.mp4.jpg",
		"events": [{
			"time": 1601381290000,
			"duration": 8600,
			"motion": "person",
			"rect": [0.12, 0.08, 0.34, 0.6]
		}, {
			"time": 1601381201000,
			"duration": 0,
			"motion": "motion"
		}]
	}]
}
```

* `events` - motion events in descending order. Missing if there was no motion. Empty if motion started in the previous recording and continued in this one.
  * `time` - start of motion (Unix timestamp in milliseconds). Position in the video is `events.time` - `time` of the recording.
  * `duration` - duration of motion in milliseconds, 0 if unknown.
  * `motion` - `face`, `person`, `vehicle`, `pet`, `motion`, or `audio`.
  * `rect` (optional) - motion area: left, top, right, bottom (0..1 of image size).

## Get file

GET `/api/v1/get_file?token=<string>&type=<string>&file=<string>`

* `file` (mandatory) - filename returned by `/api/v1/get_cam_event_list` to be requested (image or video)
* `type` (optional) - `smb` for files on SMB server. It is already in `video` and `image` returned by `/api/v1/get_cam_event_list`, e.g. `/api/v1/get_file?type=smb&file=/Front%20yard/2020-09-29%2010.51.26%2043sec%20motion.mp4`.

Example:
```
https://192.168.0.3/api/v1/get_file?file=/Front%20yard/2020-09-29%2010.51.26%2043sec%20motion.mp4.jpg&token=d6bdc406225bf6bb6ecf720e97e8927acfe52022
```

## Get status
Access: admin

GET `/api/v1/get_status?token=<string>&cameraId=<number>`

* `cameraId` (optional) - camera ID returned by `/api/v1/get_cam_list` request. If empty, global status returned.

Example:
```
https://192.168.0.3/api/v1/get_status?token=d6bdc406225bf6bb6ecf720e97e8927acfe52022
https://192.168.0.3/api/v1/get_status?token=d6bdc406225bf6bb6ecf720e97e8927acfe52022&cameraId=182399567
```

Global JSON payload:
```
{
	"data": {
		"backgroundMode": true,
		"cpuUsagePercents": 0,
		"cpuFrequencyMhz": 2014,
		"temperature": -1,
		"memoryAvailable": 1089949696,
		"memoryUsed": 490082304,
		"threadsUsed": 73,
		"threadsRunnableUsed": 20,
		"processes": [{
			"name": "UI",
			"memoryUsed": 38047744
		}, {
			"name": "Watchdog",
			"memoryUsed": 29640704
		}, {
			"name": "WebServer",
			"memoryUsed": 231104512
		}, {
			"name": "Background",
			"memoryUsed": 193558528
		}],
		"batteryLevel": 100,
		"batteryStatus": "charging",
		"uptime": 23160200,
		"networkInBps": 76103,
		"networkOutBps": 0,
		"streamProfile": 0,
		"powerSafeMode": false,
		"notifications": true,
		"rootAvailable": false,
		"spaceAvailable": 1849597952,
		"liveConnections": 1,
		"motionCameras": ["Front yard"],
		"backgroundStats": {
			"uptimeMs": 23160200,
			"stopped": false,
			"recordingBytesPerSec": 452100,
			"recordingFps": 29.8,
			"networkInBps": 481200,
			"recordedBytes": 1073741824,
			"deletedBytes": 536870912,
			"motionCameras": ["Front yard"],
			"lastMotionCamera": "Front yard",
			"lastMotionMs": 1766172450000,
			"windowStartMs": 1766089200000,
			"bucketMs": 900000,
			"buckets": 96,
			"recordings": [{
				"cameraId": 182399567,
				"name": "Front yard",
				"counts": [0, 0, 3, 2]
			}],
			"events": [{
				"cameraId": 182399567,
				"name": "Front yard",
				"counts": [0, 0, 1, 0]
			}],
			"cameras": [{
				"id": 182399567,
				"name": "Front yard",
				"tags": ["Home", "Garage"],
				"details": [
					"[Local] 1.20 GB / 10.00 GB",
					"",
					"Continuous recording",
					" - Record to local storage"
				]
			}]
		}
	}
}
```

* `backgroundStats` (optional) - Background mode statistics. Present when Background mode is running (or recently stopped while the `:Background` process is still alive).
  * `uptimeMs` - Background mode uptime in milliseconds.
  * `stopped` - `true` if Background mode has stopped and the stats represent its last state.
  * `recordingBytesPerSec` - current recording write speed in bytes per second (0 when stopped).
  * `recordingFps` - current total recording frame rate across all cameras (0 when stopped).
  * `networkInBps` - current incoming network speed of Background mode in bytes per second (0 when stopped).
  * `recordedBytes` - total bytes recorded since Background mode started.
  * `deletedBytes` - total bytes deleted by quota cleanup since Background mode started.
  * `motionCameras` - names of cameras with motion currently detected in Background mode.
  * `lastMotionCamera` (optional) - name of the camera with the most recent motion event.
  * `lastMotionMs` (optional) - Unix timestamp in milliseconds of the most recent motion event. Returned together with `lastMotionCamera`.
  * `windowStartMs` - Unix timestamp in milliseconds of the first bucket in `recordings` and `events`.
  * `bucketMs` - duration of each bucket in milliseconds (900000 = 15 min).
  * `buckets` - number of buckets in each `counts` array (96 = 24 hours).
  * `recordings` - per-camera MP4 recording counts over the last 24 hours (`cameraId`, `name`, `counts` array of length `buckets`). Only cameras with at least one recording are included.
  * `events` - per-camera motion/object event counts over the last 24 hours (`cameraId`, `name`, `counts` array of length `buckets`). Only cameras with at least one event are included.
  * `cameras` - cameras running in Background mode: `id`, `name`, `tags`, and `details` (lines describing storage usage, continuous recording, and motion detection configuration).

Camera JSON payload:
```
{
	"data": {
		"motion": true,
		"recordingWeb": true,
		"recording": true,
		"battery_level": 20,
		"battery_charging": false
	}
}
```
* `motion` - motion detected recently.
* `recordingWeb` - recording started via `/api/v1/start_recording`.
* `recording` - camera is being recorded at the moment for any reason (recording started in the app or via web server, recording on motion).
* `battery_level` (optional) - battery charge level in percents (`0`..`100`). Returned for battery-powered cameras only when the level is known.
* `battery_charging` (optional) - `true` if camera battery is charging (AC adapter or solar panel), `false` otherwise. Returned together with `battery_level`.

## Get MJPEG and JPEG video streams
Access: guest, admin

GET `/axis-cgi/mjpg/video.cgi`

Used to request a Motion JPEG video stream with specified arguments.

GET `/axis-cgi/jpg/image.cgi`

Request for single JPEG.

```
http://<servername>/axis-cgi/mjpg/video.cgi[?<argument>=<value>[&<argument>=<value>...]]
http://<servername>/axis-cgi/jpg/image.cgi[?<argument>=<value>[&<argument>=<value>...]]
```

Parameters:
* `camera=<int>` (optional) - select video source. 1..n.
* `fps=<int>` (optional) - image frame rate. 0 - unlimited.
* `compression=<int>` (optional) - adjust image compression level, 0..100. Higher values correspond to higher compression, that is lower quality and smaller image size.
* `resolution=<string>` (optional) - resolution [width]x[height] of the returned image, e.g. `640x480`.


Examples:
```
http://192.168.0.3:8083/axis-cgi/mjpg/video.cgi
http://192.168.0.3:8083/axis-cgi/jpg/image.cgi
http://192.168.0.3:8083/axis-cgi/mjpg/video.cgi?camera=2&fps=1&compression=80&resolution=320x240
http://192.168.0.3:8083/axis-cgi/jpg/image.cgi?camera=3&compression=50&resolution=480x640
http://pastebin.com/NCWWSQxa (matrix 2x2)
```

## Get MP4 video stream
Access: guest, admin (audio: admin)

GET `/axis-cgi/media.cgi?container=mp4`

Used to request a live progressive (fragmented) MP4 video stream. Compatible with Axis VAPIX "Media stream over HTTP" API. Video is always sent in the camera's original codec (H.264/H.265, no transcoding). Audio is included only if requested with `audio=1`.

```
http://<servername>/axis-cgi/media.cgi?container=mp4[&<argument>=<value>...]
```

Parameters:
* `container=mp4` (required) - container format. `mp4` or `mp4mux` (see below) are supported (Axis default `matroska` is not supported).
* `camera=<int>` (optional) - select video source. 1..n.
* `cameraId=<int>` (optional) - camera ID returned by `/api/v1/get_cam_list` request.
* `audio=<int>` (optional) - `1` adds camera audio track, `0` (default) - video only. Requires admin access, ignored for guests (video only stream is sent).

Other Axis parameters (`videocodec`, `resolution`, `fps`, `compression`, etc.) are ignored.

The response `Content-Type` contains the RFC 6381 codecs string needed for Media Source Extensions, e.g. `video/mp4; codecs="avc1.64001F"` or `video/mp4; codecs="hvc1.1.6.L93.B0"`. With audio track: `video/mp4; codecs="avc1.64001F, mp4a.40.2"`.

Audio track (`audio=1`):
* Camera audio (any codec supported by tinyCam, e.g. G.711, AAC, Opus) is decoded and re-encoded to AAC-LC, 48 kHz, mono, 64 kbps, since browsers support only AAC/Opus in MP4.
* Audio track is always present in the init segment, even if the camera does not send audio. Silence is sent then. Audio gaps are filled with silence as well, so playback is never stalled waiting for audio.
* Audio and video share the same timeline. Audio fragments (`moof` + `mdat` with one or more AAC frames, 1024 samples each) are interleaved with video fragments.
* Audio volume, amplification and squelch are the same as for `/axis-cgi/audio/receive.wav`.

The stream is an init segment (`ftyp` + `moov`) followed by one `moof` + `mdat` fragment per video frame. When the camera's video parameters change (e.g. resolution), a new init segment is sent in the same stream and the timeline continues, so it can be appended into the same MSE `SourceBuffer`. The stream is closed only if the video codec changes (H.264 <-> H.265). Clients should reconnect.

Returns `415 Unsupported Media Type` if the camera video codec is not H.264/H.265 (e.g. MJPEG cameras). Use `/axis-cgi/mjpg/video.cgi` instead.

Examples:
```
http://192.168.0.3:8083/axis-cgi/media.cgi?container=mp4&camera=2
ffplay "http://192.168.0.3:8083/axis-cgi/media.cgi?container=mp4&cameraId=1234&token=d6bdc406225bf6bb6ecf720e97e8927acfe52022"
ffplay "http://192.168.0.3:8083/axis-cgi/media.cgi?container=mp4&cameraId=1234&audio=1&token=d6bdc406225bf6bb6ecf720e97e8927acfe52022"
```

## Get multiple MP4 video streams in a single connection
Access: guest, admin

GET `/axis-cgi/media.cgi?container=mp4mux`

Used to request live MP4 video streams of several cameras multiplexed into a single HTTP connection, e.g. for multiple cameras layouts. Browsers allow only ~6 simultaneous HTTP/1.1 connections per server, so a separate `container=mp4` stream for each camera is not possible.

```
http://<servername>/axis-cgi/media.cgi?container=mp4mux&cameraId=<int>[,<int>...]
```

Parameters:
* `container=mp4mux` (required)
* `cameraId=<int>[,<int>...]` (required) - comma separated list of up to 25 camera IDs returned by `/api/v1/get_cam_list` request.

Audio is not supported (`audio` parameter is ignored). Use `container=mp4` for a single camera with audio.

Response `Content-Type` is `application/x-tinycam-mp4-mux`. Body is a sequence of packets:

| Field | Size | Description |
|---|---|---|
| type | 1 byte | packet type, see below |
| stream index | 1 byte | camera position in `cameraId` list, 0..n-1 |
| payload length | 4 bytes, big endian | |
| payload | payload length | |

Packet types:
* `1` INIT - mime type length (2 bytes, big endian), mime type (UTF-8, e.g. `video/mp4; codecs="avc1.64001F"`), fMP4 init segment. Sent again if video parameters changed or video restarted. Client should reset decoder.
* `2` MEDIA - fMP4 media segment (`moof` + `mdat`) with one frame.
* `3` ERROR - status (2 bytes, big endian, HTTP status code), message (UTF-8).
  * `404` - camera not found or disabled. Stream of this camera is finished.
  * `415` - camera video codec is not H.264/H.265. Stream of this camera is finished. Use JPEG or MJPEG instead.
  * `503` - no video from camera. Stream continues, INIT is sent when video is available.

Returns `400 Bad Request` if `cameraId` list is invalid.

Example:
```
http://192.168.0.3:8083/axis-cgi/media.cgi?container=mp4mux&cameraId=1234,5678,9012&token=d6bdc406225bf6bb6ecf720e97e8927acfe52022
```

## Get RTSP streams

Access: guest, admin

The RTSP server starts automatically with the web server and shares its configured port (8083 by default). It supports TCP/UDP/HTTP protocols.

Stream URL:

```text
rtsp://<servername>:8083/axis-media/media.amp[?<argument>=<value>[&<argument>=<value>...]]
```

Parameters:

* `camera=<int>` (optional) - select video source. 1..n.
* `cameraId=<int>` (optional) - camera ID returned by `/api/v1/get_cam_list` request. If empty, events from all enabled cameras returned
* `user=<string>&pwd=<string>` or `token=<string>` (optional) - authentication as described below.

### Examples

TCP:

```bash
ffplay -rtsp_transport tcp "rtsp://admin:mypassword@192.168.0.3:8083/axis-media/media.amp?camera=1"
```

UDP:

```bash
ffplay -rtsp_transport udp "rtsp://admin:mypassword@192.168.0.3:8083/axis-media/media.amp?camera=1"
```


Direct RTSP over TLS (enable **Use HTTPS**):

```bash
ffplay -rtsp_transport tcp "rtsps://admin:mypassword@192.168.0.3:8083/axis-media/media.amp?camera=1" -tls_verify 0
```

For testing with an untrusted or self-signed certificate, add `-tls_verify 0` to disable certificate verification; the connection remains encrypted.

HTTP tunnel (disable **Use HTTPS**):

```bash
ffplay -rtsp_transport http "rtsp://admin:mypassword@192.168.0.3:8083/axis-media/media.amp?camera=1"
```

HTTPS tunnel (enable **Use HTTPS**):

```bash
ffplay -rtsp_transport https "rtsp://admin:mypassword@192.168.0.3:8083/axis-media/media.amp?camera=1" -tls_verify 0
```

Known client issue: the tested Homebrew ffplay 9.0 build applies `-tls_verify 0` to the HTTPS tunnel's GET connection but still verifies the certificate on its POST connection. With an untrusted certificate, GET can succeed and POST can fail with `certificate verify failed`. Direct RTSPS with `-rtsp_transport tcp -tls_verify 0` works around this tunnel-specific issue; alternatively, use a certificate trusted by the client or a client build that applies TLS options to both tunnel connections.

## Get Audio stream
Access: admin

GET `/axis-cgi/audio/receive.wav`

is used to request a WAV audio stream with specified arguments.
 `http://<servername>/axis-cgi/audio/receive.wav[?<argument>=<value>[&<argument>=<value>...]]`

Parameters:
* `camera=<int>` (optional) - select audio source. 1..n.
* `cameraId` (optional) - camera ID

Examples:
```
http://192.168.0.3:8083/axis-cgi/audio/receive.wav
http://192.168.0.3:8083/axis-cgi/audio/receive.wav?camera=2
```

## PTZ control
Access: admin

GET `/axis-cgi/com/ptz.cgi`

Parameters:
* `camera=<int>` (optional) - select video source. 1..n.
* `continuouspantiltmove=<int>,<int>` (optional) - continuous pan/tilt motion. Positive values mean right (pan) and up (tilt), negative values mean left (pan) and down (tilt). "0,0" means stop. Values as <pan speed>,<tilt speed>.
* `continuouszoommove=<int>` (optional) - continuous zoom motion. Positive values mean zoom in and negative values mean zoom out. "0" means stop.
* `continuousfocusmmove=<int>` (optional) - continuous focus motion. Positive values focus near and negative values mean focus far. "0" means stop.
* `continuousirismmove=<int>` (optional) - continuous iris motion. Positive values mean iris open and negative values mean iris close. "0" means stop.
* `move=home` (optional) - moves home.
* `gotoserverpresetno=<int>` (optional) - move to the position associated with the specified preset position number. 1..n.
* `setserverpresetno=<int>` (optional) - save the current position with the specified preset position number. 1..n.

Examples:
```
http://192.168.0.3:8083/axis-cgi/com/ptz.cgi?move=home
http://192.168.0.3:8083/axis-cgi/com/ptz.cgi?camera=2&gotoserverpresetno=3
http://192.168.0.3:8083/axis-cgi/com/ptz.cgi?camera=2&setserverpresetno=2
http://192.168.0.3:8083/axis-cgi/com/ptz.cgi?continuouspantiltmove=0,0
http://192.168.0.3:8083/axis-cgi/com/ptz.cgi?continuouspantiltmove=100,-100&continuouszoommove=100
```

## LED control
Access: admin

GET `/axis-cgi/io/lightcontrol.cgi`

Parameters:
* `camera=<int>` (optional) - select video source. 1..n.
* `action=<string>` (mandatory) - specifies light source and value. Action `L1:-100` - LED on, `L1:-0` - LED off, `L1:-50` - LED auto.

Examples:
```
http://192.168.0.3:8083/axis-cgi/io/lightcontrol.cgi?action=L1:-100
http://192.168.0.3:8083/axis-cgi/io/lightcontrol.cgi?action=L1:-0
http://192.168.0.3:8083/axis-cgi/io/lightcontrol.cgi?action=L1:-50
```

## Background mode
Access: admin.

The `root.BackgroundMode` parameter is used to switch on/off background mode in tinyCam Monitor.

GET `/param.cgi?action=update&root.BackgroundMode=<string>`

Parameters:
* `root.BackgroundMode=<string>` (mandatory) - can be `on` or `off`.


Examples:
```
http://192.168.0.3:8083/param.cgi?action=update&root.BackgroundMode=on
http://192.168.0.3:8083/param.cgi?action=update&root.BackgroundMode=off
```

## Stream profile
Access: admin

The `root.StreamProfile` parameter is used to change stream profile in tinyCam Monitor.

GET `/param.cgi?action=update&root.StreamProfile=<string>`

Parameters:
* `root.StreamProfile=<string>` (mandatory) - can be `main`, `sub` or `auto`.


Examples:
```
http://192.168.0.3:8083/param.cgi?action=update&root.StreamProfile=main
http://192.168.0.3:8083/param.cgi?action=update&root.StreamProfile=auto
```

## Notificaions
Access: admin

The `root.Notifications` parameter is used to switch on/off notifications in tinyCam Monitor.

GET `/param.cgi?action=update&root.Notifications=<string>[&tag=<string>]`

Parameters:
* `root.Notifications=<string>` (mandatory) - can be `on` or `off`.
* `tag=<string>` (optional) - tag name. If specified the app sends "Motion Detection On" or "Motion Detection Off" command to all cameras under the tag for changing on-camera motion detection.


Examples:
```
http://192.168.0.3:8083/param.cgi?action=update&root.Notifications=on
http://192.168.0.3:8083/param.cgi?action=update&root.Notifications=on&tag=Office
http://192.168.0.3:8083/param.cgi?action=update&root.Notifications=off
http://192.168.0.3:8083/param.cgi?action=update&root.Notifications=off&tag=Home
```

## Power safe mode
Access: admin only

The `root.PowerSafeMode` parameter is used to switch on/off power safe mode in tinyCam Monitor.

GET `/param.cgi?action=update&root.PowerSafeMode=<string>`

Parameters:
* `root.PowerSafeMode=<string>` (mandatory) - can be `on` or `off`.


Examples:
```
http://192.168.0.3:8083/param.cgi?action=update&root.PowerSafeMode=on
http://192.168.0.3:8083/param.cgi?action=update&root.PowerSafeMode=off
```

## Delete file
Access: admin 

`action=delete` with `root.Filename` parameter used to delete recorded MP4 or JPEG files in tinyCam Monitor.

GET `/param.cgi?action=delete&root.Filename=<string>`

Parameters:
* `root.Filename=<string>` (mandatory) - filename.

Examples:
```
http://192.168.0.3:8083/param.cgi?action=delete&root.Filename=/IPV68P2P/2016-10-21%2010.03.33.mp4
```

## Pin file
Access: admin

`action=pin` with `root.Filename` parameter used to pin recorded MP4 or JPEG files in tinyCam Monitor.

GET `/param.cgi?action=pin&root.Filename=<string>`

Parameters:
* `root.Filename=<string>` (mandatory) - filename.

Examples:
```
http://192.168.0.3:8083/param.cgi?action=pin&root.Filename=/IPV68P2P/2016-10-21%2010.03.33.mp4
```

## Unpin file
Access: admin

`action=unpin` with `root.Filename` parameter used to unpin recorded MP4 or JPEG files in tinyCam Monitor.

GET `/param.cgi?action=unpin&root.Filename=<string>`

Parameters:
* `root.Filename=<string>` (mandatory) - filename.

Examples:
```
http://192.168.0.3:8083/param.cgi?action=unpin&root.Filename=/IPV68P2P/2016-10-21%2010.03.33_pin.mp4
```

## Reboot Android device
Access: admin. Root required.

GET `/axis-cgi/admin/restart.cgi`

Examples:
```
http://192.168.0.3:8083/axis-cgi/admin/restart.cgi
```

## Start/stop recording
Access: admin

GET `/api/v1/start_recording?token=<string>&cameraId=<number>`

GET `/api/v1/stop_recording?token=<string>&cameraId=<number>`

Parameters:
* `cameraId=<int>` - camera ID returned by `/api/v1/get_cam_list` request.
* `camera=<int>` - or camera number 1..n.

Starts or stops recording of the camera which video is being streamed by the web server at the moment (e.g. live view is opened in the web client, MJPEG/JPEG/MP4 stream is requested). The request itself does not connect to the camera. Recording works regardless of the app background mode and the app live view.

* Recording destinations (local storage, cloud, FTP, Telegram) and frame rate are taken from the camera recording settings in the app.
* Recording stops automatically ~10-20 sec after the camera video is not streamed by the web server anymore.
* Recording state is not saved. It is reset on the app or web server restart.
* Stopping does not stop recording started in the app or recording on motion.

Responses:
* `200 OK` - recording started/stopped.
* `404 Not Found` - camera not found or disabled.
* `409 Conflict` - camera video is not streamed by the web server, or no recording destination enabled for the camera. Text message contains the reason.
* `501 Not Implemented` - recording is not supported by the app.

Examples:
```
http://192.168.0.3:8083/api/v1/start_recording?cameraId=182399567&token=d6bdc406225bf6bb6ecf720e97e8927acfe52022
http://192.168.0.3:8083/api/v1/stop_recording?cameraId=182399567&token=d6bdc406225bf6bb6ecf720e97e8927acfe52022
```

## Trigger motion event
Access: admin

GET `/api/v1/trigger_motion?token=<string>&cameraId=<number>`

Parameters:
* `cameraId=<int>` (optional) - camera ID returned by `/api/v1/get_cam_list` request.
* `camera=<int>` (optional) - select camera 1..n. First camera is used if both are empty.

Creates motion detected event for the camera as if motion was detected by the app. It is handled by the app background mode (notifications, recording on motion). Old `/axis-cgi/motion/createmotion.cgi` request is supported as well.

Examples:
```
http://192.168.0.3:8083/api/v1/trigger_motion?camera=2
http://192.168.0.3:8083/api/v1/trigger_motion?cameraId=182399567&token=d6bdc406225bf6bb6ecf720e97e8927acfe52022
```

# tinyCam deep links

Deep links on tinyCam app allow users to open specific screens or cameras directly within an app instead of navigating manually. They also enable integration with other Android apps, widgets, shortcuts, and automation tools.

Single cameras view:

```
tinycam://live/camera?name={name}&id={id}&pip=true
  name=<string> (optional) - camera name
  id=<int> (optional) - internal camera id
  pip=<boolean> (optional) - run in Picture-in-Picture mode
```

 Multiple cameras view:
```
 tinycam://live/layout?id=<int>&page=<int>&tag=<string>
  id=<int> (optional) - internal layout id
  page=<int> (optional) - page number 1..n
  tag=<string> (optional) - tag name
```

Multiple cameras view:

```
 tinycam://live/layout?id=<int>&page=<int>&tag=<string>
  id=<int> (optional) - internal layout id
  page=<int> (optional) - page number 1..n
  tag=<string> (optional) - tag name
```

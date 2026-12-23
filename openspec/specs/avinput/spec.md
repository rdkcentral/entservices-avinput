# avinput Specification

## Overview
Behavior contract for the AVInput Thunder plugin (`org.rdk.AVInput`), covering HDMI and Composite input handling.

## Purpose

Defines the externally observable behavior of the AVInput Thunder plugin (`org.rdk.AVInput`): HDMI and Composite input discovery, selection, signal and stream reporting, EDID and game-feature control, and the notifications it emits.

## Description
AVInput is split into a thin Thunder plugin (JSON-RPC, device-list caching, event fan-out) and an out-of-process implementation that reaches the platform only through the DeviceSettings plugin. Where the code and the generated `AVInput.md` disagree, this spec follows the code (see `openspec/changes/document-avinput-spec/design.md`).

## Requirements

### Requirement: Plugin identity and startup
The plugin SHALL be exposed through Thunder under the callsign `org.rdk.AVInput`, SHALL NOT start automatically, and SHALL require the `Platform` precondition. Its implementation SHALL run out of process and be loaded from the `AVInputImplementation` library.

#### Scenario: Default configuration
- **WHEN** the plugin configuration is generated
- **THEN** the callsign is `org.rdk.AVInput`, `autostart` is `false`, and the precondition is `Platform`

### Requirement: Plugin initialization
On activation the plugin SHALL create its implementation, subscribe to all AVInput notifications, and register the JSON-RPC methods. If the implementation cannot be created, activation SHALL fail with the message `AVInput plugin could not be initialized`.

#### Scenario: Implementation created
- **WHEN** the plugin is activated and the implementation is created within 5 seconds
- **THEN** activation succeeds and all AVInput methods and notifications are available

#### Scenario: Implementation unavailable
- **WHEN** the implementation cannot be created
- **THEN** activation returns `AVInput plugin could not be initialized`

### Requirement: Plugin deinitialization
On deactivation the plugin SHALL unsubscribe all notifications, unregister its methods, and release and terminate the out-of-process implementation. If the implementation process terminates unexpectedly, the plugin SHALL deactivate itself with a failure reason.

#### Scenario: Normal deactivation
- **WHEN** the plugin is deactivated
- **THEN** notification subscriptions are removed and the implementation process is terminated

#### Scenario: Implementation process dies
- **WHEN** the implementation process terminates unexpectedly
- **THEN** the plugin is deactivated with a failure reason

### Requirement: Plugin metadata
The plugin SHALL report API version 1.7.1 in its Thunder metadata and SHALL return an empty string from its information query.

#### Scenario: Version query
- **WHEN** the plugin metadata is requested through Thunder
- **THEN** the version is major 1, minor 7, patch 1

#### Scenario: Information query
- **WHEN** the plugin information is requested
- **THEN** an empty string is returned

### Requirement: DeviceSettings dependency
All platform access SHALL go through the DeviceSettings plugin. The plugin SHALL subscribe to HDMI-In and Composite-In platform events when DeviceSettings becomes available and SHALL unsubscribe when it becomes unavailable or when the plugin is deactivated. No AVInput notification SHALL be emitted while unsubscribed.

#### Scenario: DeviceSettings activates after AVInput
- **WHEN** DeviceSettings becomes active after AVInput
- **THEN** platform event subscriptions are made and subsequent HDMI and Composite events are forwarded

#### Scenario: DeviceSettings deactivates
- **WHEN** DeviceSettings is deactivated
- **THEN** platform event subscriptions are removed

### Requirement: Notification subscription
The implementation interface SHALL allow each notification sink to subscribe to each of the six AVInput notification types once. Subscribing an already-subscribed sink, or unsubscribing an unknown sink, SHALL fail with a general error.

#### Scenario: Duplicate subscription
- **WHEN** the same sink subscribes twice to the same notification type
- **THEN** the second subscription fails with a general error and the sink receives each event once

#### Scenario: Unknown unsubscribe
- **WHEN** a sink that never subscribed is unsubscribed
- **THEN** the call fails with a general error

### Requirement: Input type values
Methods accepting `typeOfInput` SHALL accept exactly the case-sensitive strings `HDMI` and `COMPOSITE`. Any other value SHALL be rejected as invalid.

#### Scenario: Unsupported type
- **WHEN** `startInput`, `stopInput`, or `setVideoRectangle` is called with `typeOfInput` set to `hdmi` or `USB`
- **THEN** the response has `success` set to `false`

### Requirement: Port identifier parsing
Methods taking `portId` SHALL require a string convertible to an integer. A non-numeric `portId` SHALL produce a response with `success` set to `false` without contacting the platform.

#### Scenario: Non-numeric port id
- **WHEN** `readEDID` is called with `portId` set to `HDMI0`
- **THEN** the response has `success` set to `false`

### Requirement: Failure reporting
Methods SHALL report operational failures, such as invalid arguments or an unavailable platform service, through `success` set to `false` in a normal JSON-RPC result rather than through a JSON-RPC error.

#### Scenario: Platform service unavailable
- **WHEN** a method is called while the DeviceSettings service is unavailable
- **THEN** the result is returned with `success` set to `false`

### Requirement: Input device listing
`getInputDevices` SHALL return a `devices` array whose entries contain `id`, `locator`, and `connected`. With `typeOfInput` `HDMI` or `COMPOSITE` it SHALL return only that type; without it, HDMI devices followed by Composite devices. An invalid `typeOfInput` SHALL fail with `success` set to `false`.

#### Scenario: HDMI devices
- **WHEN** `getInputDevices` is called with `typeOfInput` `HDMI`
- **THEN** each device has a zero-based `id` and a `locator` of the form `hdmiin://localhost/deviceid/<id>`

#### Scenario: Composite devices
- **WHEN** `getInputDevices` is called with `typeOfInput` `COMPOSITE`
- **THEN** each device has a `locator` of the form `cvbsin://localhost/deviceid/<id>`

#### Scenario: Composite connection state
- **WHEN** the platform reports more than two Composite ports
- **THEN** only ports 0 and 1 can report `connected` `true`

#### Scenario: No type given
- **WHEN** `getInputDevices` is called without parameters
- **THEN** the array contains all HDMI devices followed by all Composite devices

#### Scenario: Invalid type
- **WHEN** `getInputDevices` is called with `typeOfInput` `FOO`
- **THEN** the call fails with `success` set to `false`

### Requirement: Input device list freshness
`getInputDevices` SHALL answer from a cached list per input type. The cache SHALL be refreshed when DeviceSettings becomes available, updated on each device-change event for the affected type, and cleared when DeviceSettings becomes unavailable.

#### Scenario: Hot-plug updates the list
- **WHEN** an HDMI device-change event is received
- **THEN** a later `getInputDevices` for `HDMI` reflects the new connection state

#### Scenario: DeviceSettings goes away
- **WHEN** DeviceSettings is deactivated
- **THEN** `getInputDevices` returns an empty `devices` array until it is refreshed

#### Scenario: Platform query fails during refresh
- **WHEN** the platform query for a type fails during a cache refresh
- **THEN** that type is cached as an empty list and `getInputDevices` still returns `success` `true`

### Requirement: Number of inputs
`numberOfInputs` SHALL return the number of HDMI input ports reported by the platform.

#### Scenario: Platform reports ports
- **WHEN** `numberOfInputs` is called and the platform reports 3 HDMI ports
- **THEN** the result is `numberOfInputs` 3 with `success` `true`

#### Scenario: Platform query fails
- **WHEN** the platform query fails
- **THEN** `success` is `false`

### Requirement: Current video mode
`currentVideoMode` SHALL return the name of the video mode currently reported for the HDMI input.

#### Scenario: Mode available
- **WHEN** `currentVideoMode` is called and the platform reports mode `1920x1080p60`
- **THEN** `currentVideoMode` is `1920x1080p60` and `success` is `true`

### Requirement: Content protection status
`contentProtected` SHALL always return `isContentProtected` `true` with `success` `true`.

#### Scenario: Any state
- **WHEN** `contentProtected` is called
- **THEN** `isContentProtected` is `true` and `success` is `true`

### Requirement: Start input
`startInput` SHALL select the given port as the active source for the given `typeOfInput`. `plane` SHALL be `0` (primary) or `1` (secondary); other values SHALL fail. For HDMI, `requestAudioMix`, `plane`, and `topMost` SHALL be applied; for Composite they SHALL be ignored.

#### Scenario: HDMI port selected
- **WHEN** `startInput` is called with `portId` `0`, `typeOfInput` `HDMI`, `plane` `0`
- **THEN** the port is selected and `success` is `true`

#### Scenario: Invalid plane
- **WHEN** `startInput` is called with `plane` `2`
- **THEN** `success` is `false` and no port is selected

#### Scenario: Composite port selected
- **WHEN** `startInput` is called with `typeOfInput` `COMPOSITE` and `requestAudioMix` `true`
- **THEN** the Composite port is selected, `requestAudioMix` and `topMost` are ignored, and `success` is `true`

#### Scenario: Platform rejects selection
- **WHEN** the platform fails to select the port
- **THEN** `success` is `false`

### Requirement: Stop input
`stopInput` SHALL deselect the active port of the given `typeOfInput`. If mixer levels were previously set, it SHALL first restore the primary level to 100 and the system input level to 100.

#### Scenario: Stop HDMI input
- **WHEN** `stopInput` is called with `typeOfInput` `HDMI`
- **THEN** the HDMI port is deselected and `success` is `true`

#### Scenario: Mixer levels restored
- **WHEN** `setMixerLevels` succeeded earlier and `stopInput` is called
- **THEN** primary and system input mixer levels are reset to 100

### Requirement: Video rectangle
`setVideoRectangle` SHALL scale the active video of the given `typeOfInput` to the rectangle `x`, `y`, `w`, `h`.

#### Scenario: Valid rectangle
- **WHEN** `setVideoRectangle` is called with `0,0,1920,1080` and `typeOfInput` `HDMI`
- **THEN** the platform scales the HDMI video and `success` is `true`

### Requirement: Mixer levels
`setMixerLevels` SHALL apply `primaryVolume` to the primary audio input and `inputVolume` to the system audio input. Negative values SHALL be rejected with `success` `false`. If the primary level cannot be applied, the system input level SHALL NOT be applied.

#### Scenario: Valid levels
- **WHEN** `setMixerLevels` is called with `primaryVolume` 80 and `inputVolume` 40
- **THEN** both levels are applied and `success` is `true`

#### Scenario: Negative level
- **WHEN** `setMixerLevels` is called with `primaryVolume` -1
- **THEN** `success` is `false` and no level is applied

#### Scenario: Primary level fails
- **WHEN** applying the primary level fails
- **THEN** the system input level is not applied and `success` is `false`

### Requirement: EDID read
`readEDID` SHALL return the EDID bytes of the given HDMI port as a base64 string in `EDID`.

#### Scenario: EDID available
- **WHEN** `readEDID` is called with `portId` `0`
- **THEN** `EDID` holds the base64-encoded EDID and `success` is `true`

#### Scenario: Platform failure
- **WHEN** the platform cannot return the EDID
- **THEN** `success` is `false`

### Requirement: EDID write
`writeEDID` SHALL validate that `portId` is numeric and otherwise SHALL NOT modify any EDID. For a numeric `portId` it SHALL return `success` `true`.

#### Scenario: Numeric port
- **WHEN** `writeEDID` is called with `portId` `0` and any `message`
- **THEN** `success` is `true` and the EDID is unchanged

### Requirement: EDID version
`setEdidVersion` and `getEdidVersion` SHALL use the values `HDMI1.4` and `HDMI2.0`. Any other value to `setEdidVersion` SHALL fail with `success` `false`.

#### Scenario: Set supported version
- **WHEN** `setEdidVersion` is called with `edidVersion` `HDMI2.0`
- **THEN** the version is applied and `success` is `true`

#### Scenario: Set unsupported version
- **WHEN** `setEdidVersion` is called with `edidVersion` `HDMI_VERSION_2.0`
- **THEN** `success` is `false`

#### Scenario: Get version
- **WHEN** `getEdidVersion` is called and the port uses EDID 1.4
- **THEN** `edidVersion` is `HDMI1.4`

### Requirement: HDMI capability version
`getHdmiVersion` SHALL return `HdmiCapabilityVersion` as `1.4`, `2.0`, or `2.1`. An unrecognized platform value SHALL yield `success` `false`.

#### Scenario: HDMI 2.1 port
- **WHEN** `getHdmiVersion` is called and the port supports HDMI 2.1
- **THEN** `HdmiCapabilityVersion` is `2.1`

### Requirement: SPD infoFrame
`getRawSPD` SHALL return the SPD infoFrame of the given HDMI port as a base64 string in `HDMISPD`. `getSPD` SHALL return it as text in the form `Packet Type:<hex>,Version:<n>,Length:<n>,vendor name:<s>,product des:<s>,source info:<hex>`.

#### Scenario: Raw SPD
- **WHEN** `getRawSPD` is called with `portId` `0`
- **THEN** `HDMISPD` is the base64-encoded SPD bytes and `success` is `true`

#### Scenario: Parsed SPD
- **WHEN** `getSPD` is called with `portId` `0`
- **THEN** `HDMISPD` contains packet type, version, length, vendor name, product description, and source info

#### Scenario: SPD unavailable
- **WHEN** the platform cannot return SPD data
- **THEN** `success` is `false`

### Requirement: Supported game features
`getSupportedGameFeatures` SHALL return the list of game features reported by the platform. An empty or failed query SHALL yield `success` `false`.

#### Scenario: Features reported
- **WHEN** the platform reports `ALLM` and `VRR-HDMI`
- **THEN** `supportedGameFeatures` contains both and `success` is `true`

#### Scenario: No features
- **WHEN** the platform reports an empty list
- **THEN** `success` is `false`

### Requirement: Game feature status
`getGameFeatureStatus` SHALL return `mode` for `ALLM`, `VRR-HDMI`, `VRR-FREESYNC`, `VRR-FREESYNC-PREMIUM`, or `VRR-FREESYNC-PREMIUM-PRO` on the given port. A VRR feature SHALL be `true` only when it is the active VRR type. Other names SHALL fail.

#### Scenario: ALLM status
- **WHEN** `getGameFeatureStatus` is called with `gameFeature` `ALLM` and ALLM is active
- **THEN** `mode` is `true` and `success` is `true`

#### Scenario: ALLM query fails
- **WHEN** `gameFeature` is `ALLM` and the platform query fails
- **THEN** `mode` is `false` and `success` is `true`

#### Scenario: Active VRR type
- **WHEN** the active VRR type is FreeSync and `gameFeature` is `VRR-HDMI`
- **THEN** `mode` is `false` and `success` is `true`

#### Scenario: Unsupported feature
- **WHEN** `gameFeature` is `QFT`
- **THEN** `success` is `false`

### Requirement: VRR frame rate
`getVRRFrameRate` SHALL return the current VRR frame rate of the given HDMI port as `currentVRRVideoFrameRate`.

#### Scenario: VRR active
- **WHEN** `getVRRFrameRate` is called and the platform reports 59.94 Hz
- **THEN** `currentVRRVideoFrameRate` is 59.94 and `success` is `true`

### Requirement: ALLM and VRR EDID support
`getEdid2AllmSupport`, `setEdid2AllmSupport`, `getVRRSupport`, and `setVRRSupport` SHALL read or write the ALLM and VRR support bits in the EDID of the given HDMI port.

#### Scenario: Enable ALLM support
- **WHEN** `setEdid2AllmSupport` is called with `allmSupport` `true`
- **THEN** the EDID ALLM bit is set and `success` is `true`

#### Scenario: Read VRR support
- **WHEN** `getVRRSupport` is called and the bit is set
- **THEN** `vrrSupport` is `true`

### Requirement: ARC port identifier
`getARCPortId` SHALL return the HDMI ARC port number as a decimal string in `portId`. A negative or unavailable value SHALL yield `success` `false`.

#### Scenario: ARC port configured
- **WHEN** the platform reports ARC port 0
- **THEN** `portId` is `0` and `success` is `true`

### Requirement: Device change notification
The plugin SHALL emit `onDevicesChanged` with a `devices` array of `id`, `locator`, and `connected` when an HDMI or Composite hot-plug occurs. The array SHALL list the devices of the affected input type only.

#### Scenario: HDMI hot-plug
- **WHEN** an HDMI cable is connected on port 1
- **THEN** `onDevicesChanged` lists the HDMI devices with port 1 `connected` `true`

#### Scenario: Composite hot-plug
- **WHEN** a Composite source is disconnected from port 0
- **THEN** `onDevicesChanged` lists only Composite devices with port 0 `connected` `false`

#### Scenario: No devices
- **WHEN** the device query for the affected type returns no devices
- **THEN** `onDevicesChanged` carries an empty `devices` array

### Requirement: Signal change notification
The plugin SHALL emit `onSignalChanged` with `id`, `locator`, and `signalStatus` of `noSignal`, `unstableSignal`, `notSupportedSignal`, or `stableSignal`. Any other platform status SHALL be reported as `none`.

#### Scenario: Stable signal
- **WHEN** HDMI port 0 reports a stable signal
- **THEN** `onSignalChanged` has `locator` `hdmiin://localhost/deviceid/0` and `signalStatus` `stableSignal`

#### Scenario: Composite signal
- **WHEN** Composite port 1 reports no signal
- **THEN** `onSignalChanged` has `locator` `cvbsin://localhost/deviceid/1` and `signalStatus` `noSignal`

#### Scenario: Unknown status
- **WHEN** the platform reports a signal status outside the four known values
- **THEN** `signalStatus` is `none`

### Requirement: Input status notification
The plugin SHALL emit `onInputStatusChanged` with `id`, `locator`, `status` (`started` or `stopped`), and the `plane` last used with `startInput`.

#### Scenario: Presentation started
- **WHEN** an input starts presenting after `startInput` with `plane` `1`
- **THEN** `onInputStatusChanged` has `status` `started` and `plane` `1`

#### Scenario: Presentation stopped after stopInput
- **WHEN** `stopInput` has been called and the input stops presenting
- **THEN** `onInputStatusChanged` has `status` `stopped` and `plane` `-1`

#### Scenario: No startInput yet
- **WHEN** an input status event arrives before any `startInput` call
- **THEN** `plane` is `0`

### Requirement: Video stream info notification
The plugin SHALL emit `videoStreamInfoUpdate` with `id`, `locator`, `width`, `height`, `progressive`, `frameRateN`, and `frameRateD`. Unrecognized HDMI resolutions SHALL report 1920x1080 and unrecognized frame rates SHALL report 60000/1000. Composite streams SHALL report width 720, height 480 for 480i/480p, otherwise 576, and `progressive` `false`.

#### Scenario: HDMI 1080p59.94
- **WHEN** HDMI reports 1920x1080 progressive at 59.94 Hz
- **THEN** the event has width 1920, height 1080, `progressive` `true`, `frameRateN` 60000, `frameRateD` 1001

### Requirement: Game feature notification
The plugin SHALL emit `gameFeatureStatusUpdate` with `id`, `gameFeature`, and `mode` on ALLM changes (`ALLM`) and VRR changes (`VRR-HDMI`, `VRR-FREESYNC`, `VRR-FREESYNC-PREMIUM`, `VRR-FREESYNC-PREMIUM-PRO`). When the VRR type changes, the previous type SHALL be reported `false` before the new type is reported `true`.

#### Scenario: ALLM enabled
- **WHEN** ALLM becomes active on port 0
- **THEN** the event has `gameFeature` `ALLM` and `mode` `true`

#### Scenario: VRR type switch
- **WHEN** the active VRR type changes from `VRR-FREESYNC` to `VRR-HDMI`
- **THEN** one event reports `VRR-FREESYNC` `false` followed by one reporting `VRR-HDMI` `true`

#### Scenario: VRR ends
- **WHEN** VRR becomes inactive
- **THEN** one event reports the previous VRR type with `mode` `false`

### Requirement: AVI content type notification
The plugin SHALL emit `aviContentTypeUpdate` with `id` and `aviContentType` when the HDMI AVI infoFrame content type changes.

#### Scenario: Game content
- **WHEN** port 0 reports content type 3
- **THEN** `aviContentTypeUpdate` has `id` 0 and `aviContentType` 3

### Requirement: Asynchronous event delivery
Platform events SHALL be queued to a worker thread and delivered from there to every subscribed sink, so platform callbacks are not blocked by subscriber processing. A device-change event SHALL query the current device list on the worker thread before notifying.

#### Scenario: Callback not blocked
- **WHEN** the platform delivers a hot-plug event
- **THEN** the platform callback returns before subscribers are notified, and subscribers are notified from a worker thread

#### Scenario: Multiple subscribers
- **WHEN** two sinks are subscribed to signal changes and a signal event occurs
- **THEN** both sinks receive the event

### Requirement: Implementation shutdown
When the implementation is destroyed it SHALL close its DeviceSettings link and SHALL NOT deliver further events.

#### Scenario: Last reference released
- **WHEN** the final reference to the implementation is released
- **THEN** the DeviceSettings link is closed and no further notifications are delivered

### Requirement: Device list read cost
`getInputDevices` with `typeOfInput` `HDMI`, `COMPOSITE`, or no `typeOfInput` SHALL be answered from the cache without calling the platform.

#### Scenario: Cached read
- **WHEN** `getInputDevices` is called without parameters
- **THEN** the cached lists are returned and no DeviceSettings call is made

## Architecture / Design

```
  JSON-RPC / COM-RPC client
            |
            v
  +------------------------------+
  | AVInput plugin (in process)  |
  |  - JSON-RPC registration     |
  |  - HDMI / Composite cache    |
  |  - Notification sink -> JSON |
  +--------------+---------------+
                 | COM-RPC (IAVInput)
                 v
  +------------------------------+      +------------------+
  | AVInputImplementation        |----->| DispatchJob      |
  |  (out of process)            | queue| (worker pool)    |
  |  - argument validation       |      +------------------+
  |  - subscriber lists          |
  +------+---------------^-------+
         | calls         | events (HDMI-In / Composite-In notifications)
         v               |
  +------------------------------+
  | DeviceSettings plugin        |
  |  HDMI-In | Composite-In | Audio|
  +------------------------------+
```

| Component | Responsibility | Code |
| :-- | :-- | :-- |
| Plugin wrapper | Lifecycle, JSON-RPC registration, `getInputDevices` | `AVInput::Initialize`, `AVInput::Deinitialize`, `AVInput::getInputDevicesWrapper` |
| Device cache | Per-type device lists, refreshed on DeviceSettings activation and device events | `AVInput::refreshDeviceCache`, `AVInput::OnDeviceSettingsActivated`, `AVInput::OnDeviceSettingsDeactivated` |
| Notification sink | Converts implementation events to JSON-RPC notifications | `AVInput::Notification` |
| Implementation | Argument validation, DeviceSettings calls, event translation | `AVInputImplementation` methods |
| Subscriber registry | Six notification subscriber lists | `AVInputImplementation::Register`, `AVInputImplementation::Unregister` |
| Dispatch worker | Asynchronous event delivery | `AVInputImplementation::DispatchJob`, `AVInputImplementation::Dispatch` |
| DeviceSettings delegates | Receive HDMI-In and Composite-In platform events | `DSHDMIInNotification`, `DSCompositeInNotification` |
| Input type helper | `HDMI`/`COMPOSITE`/`ALL` conversion | `AVInputUtils::getTypeOfInput` |
| JSON device type | Device entry serialization | `InputDeviceJson` |

- `getInputDevices` is registered explicitly by the plugin because optional parameters are not supported by the Thunder 4.x code generation.

## External Interfaces
- Callsign `org.rdk.AVInput`, JSON-RPC over Thunder. Every method result also carries `success` (bool).
- Platform dependency: DeviceSettings plugin (HDMI-In, Composite-In, Audio).

### Methods

| Method | Parameters (type) | Result fields (type) |
| :-- | :-- | :-- |
| `contentProtected` | none | `isContentProtected` (bool) |
| `currentVideoMode` | none | `currentVideoMode` (string) |
| `getARCPortId` | none | `portId` (string) |
| `getEdid2AllmSupport` | `portId` (string) | `allmSupport` (bool) |
| `getEdidVersion` | `portId` (string) | `edidVersion` (string) |
| `getGameFeatureStatus` | `portId` (string), `gameFeature` (string) | `mode` (bool) |
| `getHdmiVersion` | `portId` (string) | `HdmiCapabilityVersion` (string) |
| `getInputDevices` | `typeOfInput` (string, optional) | `devices` (array of objects with `id` int, `locator` string, `connected` bool) |
| `getRawSPD` | `portId` (string) | `HDMISPD` (string, base64) |
| `getSPD` | `portId` (string) | `HDMISPD` (string) |
| `getSupportedGameFeatures` | none | `supportedGameFeatures` (string array) |
| `getVRRFrameRate` | `portId` (string) | `currentVRRVideoFrameRate` (double) |
| `getVRRSupport` | `portId` (string) | `vrrSupport` (bool) |
| `numberOfInputs` | none | `numberOfInputs` (unsigned int) |
| `readEDID` | `portId` (string) | `EDID` (string, base64) |
| `setEdid2AllmSupport` | `portId` (string), `allmSupport` (bool) | none |
| `setEdidVersion` | `portId` (string), `edidVersion` (string) | none |
| `setMixerLevels` | `primaryVolume` (int), `inputVolume` (int) | none |
| `setVRRSupport` | `portId` (string), `vrrSupport` (bool) | none |
| `setVideoRectangle` | `x`, `y`, `w`, `h` (unsigned 16-bit), `typeOfInput` (string) | none |
| `startInput` | `portId` (string), `typeOfInput` (string), `requestAudioMix` (bool), `plane` (int), `topMost` (bool) | none |
| `stopInput` | `typeOfInput` (string) | none |
| `writeEDID` | `portId` (string), `message` (string) | none |

### Notifications

| Notification | Payload (type) |
| :-- | :-- |
| `onDevicesChanged` | `devices` (array of `{id, locator, connected}`) |
| `onSignalChanged` | `id` (int), `locator` (string), `signalStatus` (string) |
| `onInputStatusChanged` | `id` (int), `locator` (string), `status` (string), `plane` (int) |
| `videoStreamInfoUpdate` | `id` (int), `locator` (string), `width` (int), `height` (int), `progressive` (bool), `frameRateN` (int), `frameRateD` (int) |
| `gameFeatureStatusUpdate` | `id` (int), `gameFeature` (string), `mode` (bool) |
| `aviContentTypeUpdate` | `id` (int), `aviContentType` (int) |

### Examples

Request `getInputDevices` for HDMI:
```json
{"jsonrpc": "2.0", "id": 1, "method": "org.rdk.AVInput.getInputDevices", "params": {"typeOfInput": "HDMI"}}
```
Response:
```json
{"jsonrpc": "2.0", "id": 1, "result": {"devices": [{"id": 0, "locator": "hdmiin://localhost/deviceid/0", "connected": true}], "success": true}}
```

Request `startInput`:
```json
{"jsonrpc": "2.0", "id": 2, "method": "org.rdk.AVInput.startInput", "params": {"portId": "0", "typeOfInput": "HDMI", "requestAudioMix": true, "plane": 0, "topMost": true}}
```
Response: `{"jsonrpc": "2.0", "id": 2, "result": {"success": true}}`

Response `getEdidVersion` (code value, not `HDMI_VERSION_2.0`):
```json
{"jsonrpc": "2.0", "id": 3, "result": {"edidVersion": "HDMI2.0", "success": true}}
```

Response `getHdmiVersion`:
```json
{"jsonrpc": "2.0", "id": 4, "result": {"HdmiCapabilityVersion": "2.1", "success": true}}
```

Invalid argument (`portId` not numeric) returns a normal result:
```json
{"jsonrpc": "2.0", "id": 5, "result": {"success": false}}
```

Notification `onSignalChanged`:
```json
{"jsonrpc": "2.0", "method": "org.rdk.AVInput.onSignalChanged", "params": {"id": 0, "locator": "hdmiin://localhost/deviceid/0", "signalStatus": "stableSignal"}}
```

### Documentation Status
- `AVInput.md` is generated, omits `getInputDevices`, and differs from the code on `edidVersion`, `getHdmiVersion` and `getARCPortId`; this spec follows the code.
- `plugin/README.md` describes version `org.rdk.AVInput.1` and events `onAVInputActive`/`onAVInputInactive`, which the plugin does not emit.

## Performance
Measurable bounds the plugin currently provides:

| Metric | Bound | Requirement |
| :-- | :-- | :-- |
| Activation: implementation creation | at most 5000 ms, otherwise activation fails | Plugin initialization |
| `getInputDevices` (`HDMI`, `COMPOSITE`, no type) | 0 platform calls per request | Device list read cost |
| Platform callback duration | does not include subscriber processing | Asynchronous event delivery |

- No latency or throughput targets for the other methods are defined.
- No automated performance tests exist and no results are recorded.

## Security

### Threat Analysis

| Threat | Surface | Specified mitigation |
| :-- | :-- | :-- |
| Malformed parameters | All methods | Non-numeric `portId`, unknown `typeOfInput`, `plane` outside 0 and 1, and negative volumes are rejected with `success` `false` before any platform call (Port identifier parsing, Input type values, Start input, Mixer levels) |
| Unbounded output | `readEDID`, `getRawSPD`, `getSPD` | Data is read into fixed 256-byte buffers |
| EDID tampering | `writeEDID` | The method never modifies an EDID (EDID write) |
| Unauthorized audio/video control | `startInput`, `stopInput`, `setMixerLevels`, `setVideoRectangle`, `set*` methods | Not enforced by the plugin; relies on Thunder-level access control (see Open Queries) |
| Implementation fault | Out-of-process implementation | A crash deactivates the plugin without taking down the framework (Plugin deinitialization) |
| Platform service unavailable | All platform-backed methods | Calls fail with `success` `false` (Failure reporting) |

### Security Requirements
- Argument validation requirements listed above apply to every method taking `portId`, `typeOfInput`, `plane`, or volume values.
- Failure reporting never exposes platform error codes to clients.

### Security Validation
- L1 negative-path tests (`*_InvalidParameters`, `*_ErrorCase`, `*Failure`) exist for argument validation and platform failure.
- No fuzzing or dedicated security tests exist.

## Versioning & Compatibility
- Versioning scheme: Thunder plugin metadata `major.minor.patch`, currently 1.7.1, defined in the plugin source (see Requirement: Plugin metadata). Each version change requires a labeled entry (Added, Changed, Deprecated, Removed, Fixed, Security) in `plugin/CHANGELOG.md`; the `update-changelog-and-api-version` workflow supports this.
- Compatibility: the callsign `org.rdk.AVInput`, method names, parameter names and wire values in this spec are the compatibility surface. Wire values follow the code, not `AVInput.md` (see Open Queries). Changes to them are made through an OpenSpec change that modifies the affected requirement.
- Migration: `getInputDevices` is registered by hand because Thunder 4.x cannot generate optional parameters; the source plans to drop this once Thunder 5.x is used. Clients keep calling the same method name.

## Conformance Testing & Validation
- L1 tests in `Tests/L1Tests/tests/test_AVInput.cpp`: 94 gtest cases in fixtures `AVInputTest`, `AVInputDsTest`, `AVInputInit` and `AVInputEvents`. Case names map to methods (`AVInputInit.startInput_HDMI`) and notifications (`AVInputEvents.onSignalChangedStableHDMI`).
- Running: see `Tests/README.md` (workflow `tests-trigger.yml` through `act`, or the GitHub workflow). `L1-tests.yml` builds with gcc and coverage, then runs tests, valgrind and lcov coverage only when `RDK_SERVICES_L1_TEST` is `ON`; it is currently `OFF`, so those steps are skipped.
- Interpreting: a failing case name identifies the method or notification; `_InvalidParameters` and `_ErrorCase` cases cover the failure requirements.
- `Tests/L2Tests/tests/test_foo_IN.cpp` is a placeholder only.
- Gaps: `getARCPortId`, DeviceSettings subscription handling, the device cache and the mixer reset in `stopInput` have no L1 test.
- No test results are recorded in the repository.

## Covered Code
- plugin/AVInput.cpp:
    - AVInput::AVInput
    - AVInput::~AVInput
    - AVInput::Initialize
    - AVInput::Deinitialize
    - AVInput::getInputDevices
    - AVInput::refreshDeviceCache
    - AVInput::getInputDevicesWrapper
    - AVInput::Information
    - AVInput::Deactivated
    - AVInput::Notification::OnDevicesChanged
    - AVInput::OnDeviceSettingsActivated
    - AVInput::OnDeviceSettingsDeactivated
- plugin/AVInput.h:
    - AVInput
    - AVInput::Notification
- plugin/AVInputImplementation.cpp:
    - AVInputImplementation::AVInputImplementation
    - AVInputImplementation::~AVInputImplementation
    - AVInputImplementation::Configure
    - AVInputImplementation::OnDeviceSettingsActivated
    - AVInputImplementation::OnDeviceSettingsDeactivated
    - AVInputImplementation::Register
    - AVInputImplementation::Unregister
    - AVInputImplementation::Register*Notification / Unregister*Notification (six pairs)
    - AVInputImplementation::dispatchEvent
    - AVInputImplementation::Dispatch
    - AVInputImplementation::ContentProtected
    - AVInputImplementation::NumberOfInputs
    - AVInputImplementation::CurrentVideoMode
    - AVInputImplementation::StartInput
    - AVInputImplementation::StopInput
    - AVInputImplementation::SetVideoRectangle
    - AVInputImplementation::getInputDevices
    - AVInputImplementation::GetInputDevices
    - AVInputImplementation::WriteEDID
    - AVInputImplementation::ReadEDID
    - AVInputImplementation::AVInputHotplug
    - AVInputImplementation::AVInputSignalChange
    - AVInputImplementation::AVInputStatusChange
    - AVInputImplementation::AVInputVideoModeUpdate
    - AVInputImplementation::hdmiInputAviContentTypeChange
    - AVInputImplementation::AVInputALLMChange
    - AVInputImplementation::AVInputVRRChange
    - AVInputImplementation::onHdmiIn* / onCompositeIn* forwarders
    - AVInputImplementation::GetSupportedGameFeatures
    - AVInputImplementation::GetGameFeatureStatus
    - AVInputImplementation::getALLMStatus
    - AVInputImplementation::getVRRStatus
    - AVInputImplementation::GetVRRFrameRate
    - AVInputImplementation::GetRawSPD
    - AVInputImplementation::GetSPD
    - AVInputImplementation::SetMixerLevels
    - AVInputImplementation::SetEdid2AllmSupport
    - AVInputImplementation::GetEdid2AllmSupport
    - AVInputImplementation::GetVRRSupport
    - AVInputImplementation::SetVRRSupport
    - AVInputImplementation::GetHdmiVersion
    - AVInputImplementation::SetEdidVersion
    - AVInputImplementation::GetEdidVersion
    - AVInputImplementation::GetARCPortId
- plugin/AVInputImplementation.h:
    - AVInputImplementation
    - AVInputImplementation::DispatchJob::DispatchJob
    - AVInputImplementation::DispatchJob::~DispatchJob
    - AVInputImplementation::DispatchJob::Create
    - AVInputImplementation::DispatchJob::Dispatch
    - AVInputImplementation::DSHDMIInNotification
    - AVInputImplementation::DSCompositeInNotification
- plugin/AVInputUtils.cpp:
    - AVInputUtils::getTypeOfInput
- plugin/AVInputJsonData.h:
    - InputDeviceJson
- plugin/AVInput.config:
    - callsign, autostart, preconditions, root configuration
- plugin/AVInput.conf.in:
    - callsign, autostart, precondition, root configuration
- Tests/L1Tests/tests/test_AVInput.cpp:
    - AVInputTest, AVInputDsTest, AVInputInit, AVInputEvents fixtures

---

## Open Queries
- Is `writeEDID` intentionally a no-op that only validates `portId`?
- Is `contentProtected` intentionally constant `true`?
- `setMixerLevels` clamps values above 100 internally but calls the audio service with the original values; which is intended? Not specified here.
- `getInputDevices` with `typeOfInput` `ALL` returns an empty list; intended? Not specified here.
- Code and `AVInput.md` differ on `edidVersion` (`HDMI1.4`/`HDMI2.0` vs `HDMI_VERSION_2.0`), `getHdmiVersion` (`2.1` vs `HDMI_VERSION_2.1`), and `getARCPortId` (numeric string vs `HDMI0`); should `AVInput.md` or the code change?
- Should latency or throughput targets be defined for the methods other than activation and cached reads?
- Access control for `startInput`, `stopInput`, `setMixerLevels`, `setVideoRectangle` and the `set*` methods is left to Thunder; should the plugin enforce it?
- `L1-tests.yml` sets `RDK_SERVICES_L1_TEST` to `OFF`, so L1 execution, valgrind and coverage are skipped in CI; is that intended?
- `plugin/README.md` is stale (`org.rdk.AVInput.1`, `onAVInputActive`); should it be updated?
- `getARCPortId` needs an L1 test.
- The `## Purpose` and `### Requirement:` structure is kept alongside the template sections because `openspec validate` requires it.

## References
- openspec/changes/document-avinput-spec/proposal.md
- openspec/changes/document-avinput-spec/design.md
- openspec/changes/document-avinput-spec/tasks.md
- AVInput.md (generated API documentation)
- plugin/README.md

## Change History
- 2026-12-23 - openspec-templater - Restructured to match spec template.
- 2026-12-23 - openspec-coverage - Added architecture diagram and component map, type tables and examples, performance, security and versioning content, three requirements for dispatch, shutdown and cached reads, and Covered Code entries for previously orphaned methods.

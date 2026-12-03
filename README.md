# @talkvee/react-native-veeclip-recorder

A native React Native recorder for creating Talkvee VeeClip-style duet videos from local and remote WebRTC video streams.

The package provides a JavaScript API for checking native support, starting a recording, and stopping it to return an MP4 file and optional thumbnail. Native Android and iOS implementations compose the recorded views and produce media files for the Talkvee app.

[![MIT License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

## Features

- Records local and remote WebRTC views together.
- Supports vertical or horizontal layouts.
- Supports an optional recording duration.
- Supports an optional watermark.
- Returns the recorded MP4 URI.
- Returns an optional thumbnail URI.
- Provides native implementations for Android and iOS.
- Includes a React Native example application.

## How It Works

1. A host application renders the local and remote WebRTC video streams using native RTC views.
2. The JavaScript API obtains node handles for those views.
3. `startRecording` sends the handles and recording options to the native module.
4. Android or iOS captures and combines the visual streams according to the selected layout.
5. `stopRecording` ends the native recording and returns a local video URI and optional thumbnail URI.

## Requirements

- React Native
- React Native host application
- A compatible native development build
- Android or iOS device support
- Camera and screen/media recording permissions as required by the host application

> [!IMPORTANT]
> This package uses native modules and cannot be used directly from Expo Go or a standard JavaScript-only environment. Use a rebuilt native development or production application.

## Installation

Using npm:

```bash
npm install @talkvee/react-native-veeclip-recorder
```

Using Yarn:

```bash
yarn add @talkvee/react-native-veeclip-recorder
```

### Android

Rebuild the Android application after installation:

```bash
npx react-native run-android
```

The Android native implementation is included in the package and is linked through the React Native package configuration.

### iOS

Install CocoaPods dependencies:

```bash
cd ios
bundle install
bundle exec pod install
cd ..
```

Then rebuild the application:

```bash
npx react-native run-ios
```

## JavaScript API

### `isSupported()`

Checks whether native recording is supported on the current device.

```ts
import { isSupported } from '@talkvee/react-native-veeclip-recorder';

const supported = await isSupported();

if (!supported) {
  console.warn('Native VeeClip recording is not supported');
}
```

Returns:

```ts
Promise<boolean>
```

### `startRecording()`

Starts recording a local and remote WebRTC view pair.

```ts
import { findNodeHandle } from 'react-native';
import { startRecording } from '@talkvee/react-native-veeclip-recorder';

await startRecording(
  findNodeHandle(localRtcView),
  findNodeHandle(remoteRtcView),
  {
    layout: 'vertical',
    durationSec: 30,
    watermark: true,
  }
);
```

Signature:

```ts
startRecording(
  localViewTag: number | null,
  remoteViewTag: number | null,
  options: {
    layout?: 'vertical' | 'horizontal';
    durationSec?: number;
    watermark?: boolean;
  }
): Promise<void>
```

Options:

| Option | Type | Description |
|---|---|---|
| `layout` | `'vertical' \| 'horizontal'` | Arranges the local and remote views. |
| `durationSec` | `number` | Requested maximum recording duration in seconds. |
| `watermark` | `boolean` | Enables or disables package/app watermark rendering. |

Both view tags may be `null` if one view is unavailable, but host applications should supply both for a true dual-stream duet recording.

### `stopRecording()`

Stops the recording and returns media information.

```ts
import { stopRecording } from '@talkvee/react-native-veeclip-recorder';

const recording = await stopRecording();

console.log(recording.videoUri);
console.log(recording.mimeType);
console.log(recording.thumbnailUri);
```

Signature:

```ts
stopRecording(): Promise<{
  videoUri: string;
  mimeType: string;
  thumbnailUri?: string;
}>
```

Result fields:

| Field | Type | Description |
|---|---|---|
| `videoUri` | `string` | Local URI of the recorded MP4 file. |
| `mimeType` | `string` | Recorded media MIME type, normally `video/mp4`. |
| `thumbnailUri` | `string` | Optional local URI of a generated thumbnail. |

## Example with WebRTC Views

```tsx
import React, { useRef } from 'react';
import { findNodeHandle } from 'react-native';
import {
  startRecording,
  stopRecording,
} from '@talkvee/react-native-veeclip-recorder';

export function VeeClipRecorder({ localStream, remoteStream }) {
  const localViewRef = useRef(null);
  const remoteViewRef = useRef(null);

  const start = async () => {
    await startRecording(
      findNodeHandle(localViewRef.current),
      findNodeHandle(remoteViewRef.current),
      {
        layout: 'vertical',
        durationSec: 30,
        watermark: true,
      }
    );
  };

  const stop = async () => {
    const result = await stopRecording();
    console.log('Recorded video:', result.videoUri);
  };

  return null;
}
```

The exact `<RTCView>` implementation depends on the WebRTC package used by the application. Use the native view instance when calling `findNodeHandle`.

## Permissions

The host application should request any required runtime permissions before recording:

- Camera
- Microphone
- Media storage on older Android versions
- Photo library or media access on iOS if the app stores recordings externally

Permission handling is the responsibility of the host application; this package performs native recording but does not replace the application's permission system.

## Android Implementation

The Android native module is stored in:

```text
android/src/
```

Android implementation details may include:

- Kotlin native module code.
- Native view handling.
- Screen or media composition.
- MP4 output generation.
- Thumbnail generation.

Build the native Android project after changing Kotlin or Gradle files.

## iOS Implementation

The iOS native module is stored in:

```text
ios/
```

The package uses an Objective-C++ bridge:

- `VeeclipRecorder.h`
- `VeeclipRecorder.mm`

A podspec is provided at:

```text
react-native-veeclip-recorder.podspec
```

Run CocoaPods installation after native changes or pod dependency updates.

## Example Application

An example React Native application is included in:

```text
example/
```

Start Metro:

```bash
cd example
yarn start
```

Run Android:

```bash
cd example
yarn android
```

Run iOS:

```bash
cd example
bundle install
bundle exec pod install
yarn ios
```

The example package also includes web, Android, and iOS build scripts in `example/package.json`.

## Development

Prerequisites:

- Node.js 20 or newer
- Yarn
- Android Studio and Android SDK
- Xcode and CocoaPods for iOS

Install dependencies:

```bash
yarn install
```

Build distributable JavaScript and TypeScript output:

```bash
yarn build
```

Clean generated build output:

```bash
yarn clean
```

Development documentation is available in:

- [CONTRIBUTING.md](CONTRIBUTING.md)
- [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)

## Package Structure

```text
react-native-veeclip-recorder/
├── src/                  # TypeScript JavaScript API
├── lib/                  # Generated module and type output
├── android/              # Android Kotlin/native implementation
├── ios/                  # iOS Objective-C++ implementation
├── example/              # Example React Native application
├── react-native.config.js
├── react-native-veeclip-recorder.podspec
└── package.json
```

## Troubleshooting

### Module Is Not Linked

If JavaScript throws a linking error:

1. Rebuild the React Native app.
2. Run iOS `pod install` for iOS builds.
3. Confirm the package is installed in `package.json`.
4. Run from a development build, not Expo Go.
5. Restart Metro with a cache reset:

```bash
npx react-native start --reset-cache
```

### `findNodeHandle` Returns `null`

- Confirm the RTC view is mounted.
- Call `findNodeHandle` after the view has rendered.
- Confirm refs are attached to the native view rather than a wrapper component.

### Android Recording Fails

- Confirm camera and microphone permissions.
- Confirm the native module is included in the rebuilt APK.
- Check Android manifest declarations.
- Test native recorder support with `isSupported()`.
- Confirm the selected Android architecture and installed dependencies are compatible.

### iOS Recording Fails

- Run CocoaPods installation again.
- Confirm required iOS privacy descriptions exist in the host app.
- Rebuild the app after native dependency changes.
- Test a physical device if simulator support differs.

### Recorded File Cannot Be Played

- Confirm `mimeType` is `video/mp4`.
- Verify that `videoUri` is accessible to the host application.
- Copy or upload the file before temporary app storage is cleared.
- Test using a native media viewer or an upload/playback service.

## Publishing

Before publishing a new version:

1. Update the package version in `package.json`.
2. Run `yarn build`.
3. Test Android and iOS implementations.
4. Verify generated files in `lib/`.
5. Publish the package using the repository's normal npm or GitHub package workflow.

## Contributing

Contributions are welcome.

Please read:

- [CONTRIBUTING.md](CONTRIBUTING.md)
- [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)

## License

MIT License. See [LICENSE](LICENSE).

# Expo SDK 54 --- Camera (`expo-camera`) --- Hinglish Notes

> **Exam Target:** Expo Go + Expo SDK 54\
> **Package:** `expo-camera`\
> **SDK 54 recommended version:** `~17.0.10`

------------------------------------------------------------------------

## 1. `expo-camera` kya hai?

`expo-camera` Expo ka library hai jo React Native app ko device ke
camera ke saath interact karne deta hai.

Isse hum:

-   Live camera preview dikha sakte hain
-   Photo le sakte hain
-   Video record kar sakte hain
-   Front/back camera switch kar sakte hain
-   Flash aur torch control kar sakte hain
-   Zoom control kar sakte hain
-   QR code / barcode scan kar sakte hain

SDK 54 mein main camera component **`CameraView`** hai.

------------------------------------------------------------------------

## 2. Installation

``` bash
npx expo install expo-camera
```

SDK 54 ke liye package version approximately:

``` text
expo-camera ~17.0.10
```

------------------------------------------------------------------------

## 3. Basic Import

``` js
import {
  CameraView,
  useCameraPermissions
} from 'expo-camera';
```

------------------------------------------------------------------------

# 4. Camera ka Basic Flow

Camera use karne ka normal flow:

``` text
Install expo-camera
       ↓
Camera permission request
       ↓
Permission granted?
   ↙           ↘
 YES            NO
  ↓              ↓
CameraView    Permission request
  ↓
Photo / Video / QR scan
```

**Important:** Camera access ke liye permission required hai.

------------------------------------------------------------------------

# 5. Camera Permission

Camera permission ke liye easiest hook:

``` js
const [permission, requestPermission] =
  useCameraPermissions();
```

Yahan:

-   `permission` → current permission information
-   `requestPermission` → user se camera permission maangne ka function

Permission status generally:

``` text
granted
denied
undetermined
```

### Meaning

  Status           Meaning
  ---------------- ----------------------------------
  `granted`        User ne permission allow kar di
  `denied`         User ne permission reject kar di
  `undetermined`   User ne abhi decision nahi liya

Permission granted check:

``` js
if (permission.granted) {
  // Camera use kar sakte hain
}
```

------------------------------------------------------------------------

# 6. Basic Camera Program

Ye code **must know** hai:

``` js
import {
  CameraView,
  useCameraPermissions
} from 'expo-camera';

import {
  View,
  Button,
  Text
} from 'react-native';

export default function App() {

  const [permission, requestPermission] =
    useCameraPermissions();

  if (!permission) {
    return <View />;
  }

  if (!permission.granted) {
    return (
      <View>
        <Text>
          Camera permission required
        </Text>

        <Button
          title="Allow Camera"
          onPress={requestPermission}
        />
      </View>
    );
  }

  return (
    <View style={{ flex: 1 }}>
      <CameraView
        style={{ flex: 1 }}
      />
    </View>
  );
}
```

### Code samjho

``` js
const [permission, requestPermission] =
  useCameraPermissions();
```

Camera permission ki current state aur request function mil raha hai.

``` js
if (!permission.granted)
```

Check kar raha hai ki permission mili ya nahi.

``` js
onPress={requestPermission}
```

Button dabane par permission maangi jayegi.

``` js
<CameraView />
```

Permission milne ke baad live camera preview show hoga.

------------------------------------------------------------------------

# 7. `CameraView`

`CameraView` live camera preview display karta hai.

Basic:

``` js
<CameraView
  style={{ flex: 1 }}
/>
```

Isko ek screen ki tarah socho:

``` text
┌──────────────────────┐
│                      │
│   LIVE CAMERA        │
│     PREVIEW          │
│                      │
└──────────────────────┘
```

------------------------------------------------------------------------

# 8. Front aur Back Camera

Camera ke do main facing modes:

``` text
front
back
```

### Back camera

``` js
<CameraView
  facing="back"
  style={{ flex: 1 }}
/>
```

### Front camera

``` js
<CameraView
  facing="front"
  style={{ flex: 1 }}
/>
```

**MCQ:** Camera type/facing values kya hain?

**Answer:** `front` and `back`

------------------------------------------------------------------------

# 9. Front/Back Camera Switch

React state use karenge:

``` js
const [facing, setFacing] =
  useState('back');
```

Switch function:

``` js
function flipCamera() {

  setFacing(
    current =>
      current === 'back'
        ? 'front'
        : 'back'
  );

}
```

Camera:

``` js
<CameraView
  facing={facing}
  style={{ flex: 1 }}
/>
```

Button:

``` js
<Button
  title="Flip Camera"
  onPress={flipCamera}
/>
```

### Logic

``` text
back
 ↓
front
 ↓
back
 ↓
front
```

------------------------------------------------------------------------

# 10. Take Photo

Photo lene ke liye camera ko `ref` dena useful hai.

Import:

``` js
import { useRef } from 'react';
```

Ref:

``` js
const cameraRef = useRef(null);
```

Camera:

``` js
<CameraView
  ref={cameraRef}
  style={{ flex: 1 }}
/>
```

Photo:

``` js
const photo =
  await cameraRef.current
    .takePictureAsync();

console.log(photo.uri);
```

### Main API

``` text
takePictureAsync()
```

Ye photo capture karta hai aur result mein image ka URI mil sakta hai.

------------------------------------------------------------------------

# 11. Complete Take Photo Example

``` js
import {
  CameraView,
  useCameraPermissions
} from 'expo-camera';

import {
  View,
  Button,
  Text
} from 'react-native';

import { useRef } from 'react';

export default function App() {

  const cameraRef = useRef(null);

  const [permission, requestPermission] =
    useCameraPermissions();

  if (!permission) {
    return <View />;
  }

  if (!permission.granted) {
    return (
      <View>
        <Text>
          Camera permission required
        </Text>

        <Button
          title="Allow Camera"
          onPress={requestPermission}
        />
      </View>
    );
  }

  async function takePhoto() {

    const photo =
      await cameraRef.current
        .takePictureAsync();

    console.log(photo.uri);
  }

  return (
    <View style={{ flex: 1 }}>

      <CameraView
        ref={cameraRef}
        style={{ flex: 1 }}
      />

      <Button
        title="Take Photo"
        onPress={takePhoto}
      />

    </View>
  );
}
```

------------------------------------------------------------------------

# 12. `onCameraReady`

Camera preview ready hone ke baad callback milta hai:

``` js
<CameraView
  onCameraReady={() => {
    console.log('Camera ready');
  }}
/>
```

Photo lene se pehle camera ready hona important hai.

Better pattern:

``` js
const [ready, setReady] =
  useState(false);
```

``` js
<CameraView
  ref={cameraRef}
  onCameraReady={() => setReady(true)}
/>
```

Then:

``` js
async function takePhoto() {

  if (!ready) {
    return;
  }

  const photo =
    await cameraRef.current
      .takePictureAsync();

  console.log(photo.uri);
}
```

**Exam point:**

> `onCameraReady` tab call hota hai jab camera preview setup ho chuka ho
> aur camera operations ke liye ready ho.

------------------------------------------------------------------------

# 13. `takePictureAsync()` Result

Example:

``` js
const photo =
  await cameraRef.current
    .takePictureAsync();

console.log(photo);
```

Conceptually result kuch aisa ho sakta hai:

``` js
{
  uri: "...",
  width: 1920,
  height: 1080,
  format: "jpg"
}
```

Optional data ke liye:

``` js
{
  base64: "...",
  exif: {...}
}
```

------------------------------------------------------------------------

# 14. Base64 Image

Agar image ka Base64 chahiye:

``` js
const photo =
  await cameraRef.current
    .takePictureAsync({
      base64: true
    });

console.log(photo.base64);
```

**Base64:** Image/binary data ko string representation mein represent
karne ka format.

------------------------------------------------------------------------

# 15. EXIF

EXIF image metadata hota hai.

Example:

``` js
const photo =
  await cameraRef.current
    .takePictureAsync({
      exif: true
    });

console.log(photo.exif);
```

Exam mein simple definition:

> EXIF image ke metadata ko represent karta hai, jaise
> capture/device-related information.

------------------------------------------------------------------------

# 16. Flash

Flash prop:

``` js
<CameraView
  flash="on"
/>
```

Main values:

``` text
off
on
auto
```

Examples:

``` js
flash="off"
```

``` js
flash="on"
```

``` js
flash="auto"
```

**MCQ:** Flash modes?

**Answer:** `off`, `on`, `auto`

------------------------------------------------------------------------

# 17. Torch

Flash aur torch ko confuse mat karna.

### Flash

Photo capture ke time flash.

### Torch

Continuous camera light.

Enable:

``` js
<CameraView
  enableTorch={true}
/>
```

Disable:

``` js
<CameraView
  enableTorch={false}
/>
```

------------------------------------------------------------------------

# 18. Zoom

CameraView ka `zoom` prop:

``` js
<CameraView
  zoom={0.5}
/>
```

SDK 54 mein zoom value:

``` text
0 → 1
```

Generally:

``` text
0 = minimum/no zoom
1 = maximum available zoom
```

------------------------------------------------------------------------

# 19. Camera Mode

Camera do main modes mein operate kar sakta hai:

``` text
picture
video
```

Picture:

``` js
<CameraView
  mode="picture"
/>
```

Video:

``` js
<CameraView
  mode="video"
/>
```

Default mode `picture` hai.

------------------------------------------------------------------------

# 20. Video Recording

Camera ref:

``` js
const cameraRef = useRef(null);
```

Start recording:

``` js
const video =
  await cameraRef.current
    .recordAsync();

console.log(video.uri);
```

Stop recording:

``` js
cameraRef.current
  .stopRecording();
```

### Important APIs

``` text
recordAsync()
stopRecording()
```

------------------------------------------------------------------------

# 21. Simple Video Example

``` js
async function startRecording() {

  const video =
    await cameraRef.current
      .recordAsync();

  console.log(video.uri);
}
```

Stop:

``` js
function stopRecording() {

  cameraRef.current
    .stopRecording();

}
```

------------------------------------------------------------------------

# 22. Video Duration Limit

Maximum duration:

``` js
const video =
  await cameraRef.current
    .recordAsync({
      maxDuration: 10
    });
```

Meaning:

``` text
Maximum 10 seconds
```

------------------------------------------------------------------------

# 23. Video File Size Limit

``` js
await cameraRef.current.recordAsync({
  maxFileSize: 10000000
});
```

Yahan maximum file size bytes mein specify ki ja sakti hai.

------------------------------------------------------------------------

# 24. QR / Barcode Scanning

CameraView barcode scanning support karta hai.

QR-only example:

``` js
<CameraView
  style={{ flex: 1 }}

  barcodeScannerSettings={{
    barcodeTypes: ['qr']
  }}

  onBarcodeScanned={({ data }) => {
    console.log(data);
  }}
/>
```

### Important APIs

``` text
barcodeScannerSettings
onBarcodeScanned
```

------------------------------------------------------------------------

# 25. Barcode Scanner Settings

``` js
barcodeScannerSettings={{
  barcodeTypes: ['qr']
}}
```

Meaning:

> Camera ko QR code scan karne ke liye configure karo.

Multiple types:

``` js
barcodeScannerSettings={{
  barcodeTypes: [
    'qr',
    'ean13',
    'code128'
  ]
}}
```

------------------------------------------------------------------------

# 26. Barcode Result

Callback:

``` js
onBarcodeScanned={({ data }) => {
  console.log(data);
}}
```

`data` ke andar scanned information hoti hai.

For example QR code ke andar:

``` text
https://example.com
```

ho to:

``` js
console.log(data);
```

output:

``` text
https://example.com
```

------------------------------------------------------------------------

# 27. Important Barcode Types

SDK 54 mein examples:

``` text
qr
ean13
ean8
pdf417
upc_e
datamatrix
code39
code93
itf14
codabar
code128
upc_a
aztec
```

Exam mein agar "any four" aaye:

``` text
QR
EAN13
EAN8
Code128
```

------------------------------------------------------------------------

# 28. Camera `active`

Camera ko active/inactive karne ke liye:

``` js
<CameraView
  active={false}
/>
```

Useful when:

-   Navigation ke through screen change ho
-   Camera ko temporarily deactivate karna ho
-   Component mounted ho but camera active nahi chahiye

------------------------------------------------------------------------

# 29. Only One Camera Preview

Important SDK 54 point:

> Ek time par sirf **one camera preview** active hona chahiye.

Agar multiple screens par CameraView use ho raha hai, inactive camera ko
unmount/deactivate karna better hai.

------------------------------------------------------------------------

# 30. `mirror`

Front camera ko mirror karna:

``` js
<CameraView
  mirror={true}
/>
```

Default:

``` text
false
```

------------------------------------------------------------------------

# 31. Autofocus

``` js
<CameraView
  autofocus="on"
/>
```

Values:

``` text
on
off
```

SDK 54 mein default `off` hai.

------------------------------------------------------------------------

# 32. Camera Ratio

Android par camera ratio options mein:

``` text
4:3
16:9
1:1
```

Example:

``` js
<CameraView
  ratio="16:9"
/>
```

------------------------------------------------------------------------

# 33. Picture Size

Camera picture size specify kar sakte hain:

``` js
<CameraView
  pictureSize="1920x1080"
/>
```

Available sizes:

``` js
const sizes =
  await cameraRef.current
    .getAvailablePictureSizesAsync();
```

------------------------------------------------------------------------

# 34. Check Camera Availability

``` js
const available =
  await CameraView.isAvailableAsync();

console.log(available);
```

Result:

``` text
true
```

ya:

``` text
false
```

Meaning device/platform par camera available hai ya nahi.

------------------------------------------------------------------------

# 35. Camera Error

Camera start na ho paye to:

``` js
<CameraView
  onMountError={(error) => {
    console.log(error.message);
  }}
/>
```

`onMountError` camera preview mount/start hone mein error aane par
useful hai.

------------------------------------------------------------------------

# 36. Pause and Resume Preview

Pause:

``` js
await cameraRef.current
  .pausePreview();
```

Resume:

``` js
await cameraRef.current
  .resumePreview();
```

Important:

> Preview paused hone par `takePictureAsync()` nahi karna chahiye.

------------------------------------------------------------------------

# 37. Camera Permission --- Direct API

Hook ke alawa direct methods bhi available hain.

Check permission:

``` js
const permission =
  await CameraView
    .getCameraPermissionsAsync();
```

Request:

``` js
const permission =
  await CameraView
    .requestCameraPermissionsAsync();
```

------------------------------------------------------------------------

# 38. Microphone Permission

Video recording with audio ke liye microphone permission important hai.

Hook:

``` js
useMicrophonePermissions()
```

Direct request:

``` js
CameraView
  .requestMicrophonePermissionsAsync();
```

Android par audio recording ke liye:

``` text
RECORD_AUDIO
```

permission relevant hai.

------------------------------------------------------------------------

# 39. Android Permissions

Camera ke liye:

``` text
CAMERA
```

Video recording with audio ke liye:

``` text
RECORD_AUDIO
```

Camera access bina permission ke nahi karna chahiye.

------------------------------------------------------------------------

# 40. iOS Permissions

Camera:

``` text
NSCameraUsageDescription
```

Microphone:

``` text
NSMicrophoneUsageDescription
```

Ye permissions user ko explain karne ke liye use hoti hain.

------------------------------------------------------------------------

# 41. `app.json` Configuration

Development build/native configuration mein:

``` json
{
  "expo": {
    "plugins": [
      [
        "expo-camera",
        {
          "cameraPermission": "Allow this app to use your camera",
          "microphonePermission": "Allow this app to use your microphone",
          "recordAudioAndroid": true
        }
      ]
    ]
  }
}
```

Basic Expo Go practical ke liye iski zarurat usually nahi padegi, but
subjective question mein aa sakta hai.

------------------------------------------------------------------------

# 42. Most Important APIs

  API                                            Purpose
  ---------------------------------------------- -----------------------
  `CameraView`                                   Camera preview
  `useCameraPermissions()`                       Camera permission
  `takePictureAsync()`                           Photo
  `recordAsync()`                                Video
  `stopRecording()`                              Stop video
  `onCameraReady`                                Camera ready callback
  `onBarcodeScanned`                             Barcode/QR result
  `barcodeScannerSettings`                       Barcode configuration
  `pausePreview()`                               Pause preview
  `resumePreview()`                              Resume preview
  `CameraView.isAvailableAsync()`                Camera availability
  `CameraView.getCameraPermissionsAsync()`       Check permission
  `CameraView.requestCameraPermissionsAsync()`   Request permission

------------------------------------------------------------------------

# 43. Important `CameraView` Props

  Prop                       Purpose
  -------------------------- -------------------------
  `facing`                   Front/back camera
  `flash`                    Flash mode
  `enableTorch`              Continuous torch
  `zoom`                     Zoom
  `mode`                     Picture/video
  `active`                   Camera active/inactive
  `mirror`                   Mirror preview
  `autofocus`                Autofocus
  `ratio`                    Camera ratio
  `pictureSize`              Picture resolution/size
  `barcodeScannerSettings`   Barcode settings
  `onBarcodeScanned`         Barcode callback
  `onCameraReady`            Ready callback
  `onMountError`             Camera mount error

------------------------------------------------------------------------

# 44. Camera ka Full Mental Model

``` text
                 expo-camera
                      |
                 CameraView
                      |
          +-----------+-----------+
          |                       |
     Permission                 Preview
          |                       |
 useCameraPermissions()     facing / zoom /
          |                 flash / torch
          |
          +-----------+
                      |
              Camera Operations
                      |
        +-------------+-------------+
        |             |             |
      Photo         Video        Barcode
        |             |             |
takePictureAsync  recordAsync  onBarcodeScanned
                      |
                stopRecording
```

------------------------------------------------------------------------

# 45. Exam ke liye 5 Must-Know Programs

## Program 1 --- Basic Camera

``` js
const [permission, requestPermission] =
  useCameraPermissions();

if (!permission.granted) {
  return (
    <Button
      title="Allow"
      onPress={requestPermission}
    />
  );
}

return (
  <CameraView
    style={{ flex: 1 }}
  />
);
```

------------------------------------------------------------------------

## Program 2 --- Take Photo

``` js
const cameraRef = useRef(null);

const photo =
  await cameraRef.current
    .takePictureAsync();

console.log(photo.uri);
```

------------------------------------------------------------------------

## Program 3 --- Front/Back Switch

``` js
const [facing, setFacing] =
  useState('back');

function flipCamera() {

  setFacing(
    current =>
      current === 'back'
        ? 'front'
        : 'back'
  );

}
```

``` js
<CameraView
  facing={facing}
/>
```

------------------------------------------------------------------------

## Program 4 --- Video

``` js
const video =
  await cameraRef.current
    .recordAsync();
```

Stop:

``` js
cameraRef.current
  .stopRecording();
```

------------------------------------------------------------------------

## Program 5 --- QR Scanner

``` js
<CameraView
  barcodeScannerSettings={{
    barcodeTypes: ['qr']
  }}

  onBarcodeScanned={({ data }) => {
    console.log(data);
  }}
/>
```

------------------------------------------------------------------------

# 46. Likely Subjective Questions

### Q1. What is `expo-camera`?

**Answer:**

`expo-camera` is an Expo SDK library that provides access to the device
camera in React Native applications. It provides `CameraView` for live
preview and APIs for taking photos, recording videos, controlling camera
settings and scanning barcodes.

------------------------------------------------------------------------

### Q2. Explain `CameraView`.

**Answer:**

`CameraView` is the main camera component in Expo SDK 54. It displays
the live camera preview and supports properties such as `facing`,
`flash`, `zoom`, `enableTorch`, `mode`, and barcode scanning.

------------------------------------------------------------------------

### Q3. How do you request camera permission?

``` js
const [permission, requestPermission] =
  useCameraPermissions();

if (!permission.granted) {
  requestPermission();
}
```

------------------------------------------------------------------------

### Q4. How do you take a photo?

``` js
const cameraRef = useRef(null);

const photo =
  await cameraRef.current
    .takePictureAsync();

console.log(photo.uri);
```

------------------------------------------------------------------------

### Q5. How do you switch front and back cameras?

Use a state variable:

``` js
const [facing, setFacing] =
  useState('back');
```

Then toggle it:

``` js
setFacing(
  current =>
    current === 'back'
      ? 'front'
      : 'back'
);
```

And:

``` js
<CameraView facing={facing} />
```

------------------------------------------------------------------------

### Q6. How do you scan a QR code?

``` js
<CameraView
  barcodeScannerSettings={{
    barcodeTypes: ['qr']
  }}
  onBarcodeScanned={({ data }) => {
    console.log(data);
  }}
/>
```

------------------------------------------------------------------------

### Q7. What is `onCameraReady`?

`onCameraReady` callback tab execute hota hai jab camera preview
initialize ho chuka ho aur camera operations ke liye ready ho.

------------------------------------------------------------------------

### Q8. What is the difference between flash and torch?

**Flash:** Photo/video capture ke time light.

**Torch:** Continuous camera light.

------------------------------------------------------------------------

### Q9. What are the camera modes?

``` text
picture
video
```

------------------------------------------------------------------------

### Q10. What is `takePictureAsync()`?

`takePictureAsync()` camera se photo capture karta hai aur captured
image ki information, including its URI, return karta hai.

------------------------------------------------------------------------

# 47. Objective / MCQ Gold

### 1. Camera package?

`expo-camera`

### 2. Main camera component in SDK 54?

`CameraView`

### 3. Camera permission hook?

`useCameraPermissions()`

### 4. Take photo?

`takePictureAsync()`

### 5. Record video?

`recordAsync()`

### 6. Stop video?

`stopRecording()`

### 7. Front camera?

``` text
facing="front"
```

### 8. Back camera?

``` text
facing="back"
```

### 9. Flash modes?

``` text
off
on
auto
```

### 10. Zoom range?

``` text
0 → 1
```

### 11. QR scanner callback?

`onBarcodeScanned`

### 12. Barcode configuration?

`barcodeScannerSettings`

### 13. Camera ready callback?

`onCameraReady`

### 14. Android camera permission?

`CAMERA`

### 15. Android audio recording permission?

`RECORD_AUDIO`

### 16. Camera modes?

`picture`, `video`

### 17. Camera facing values?

`front`, `back`

### 18. Can multiple camera previews be active at once?

**No.** Only one camera preview should be active at a time.

### 19. Can you take a picture while preview is paused?

**No.** Resume the preview first.

### 20. SDK 54 `expo-camera` version?

`~17.0.10`

------------------------------------------------------------------------

# 48. Last-Minute Camera Cheat Sheet

If exam se 5 minutes pehle revise karna ho:

``` text
PACKAGE
expo-camera

MAIN COMPONENT
CameraView

PERMISSION
useCameraPermissions()

PHOTO
takePictureAsync()

VIDEO
recordAsync()
stopRecording()

FRONT/BACK
facing="front"
facing="back"

FLASH
off / on / auto

TORCH
enableTorch

ZOOM
0 → 1

MODE
picture / video

QR
barcodeScannerSettings
onBarcodeScanned

READY
onCameraReady

ERROR
onMountError

PAUSE
pausePreview()

RESUME
resumePreview()

ANDROID
CAMERA
RECORD_AUDIO

SDK 54
~17.0.10
```

------------------------------------------------------------------------

# 49. One-Line Memory Trick

Remember:

> **Permission → View → Ref → Photo/Video → Scan**

``` text
Permission
    ↓
CameraView
    ↓
useRef
    ↓
takePictureAsync / recordAsync
    ↓
onBarcodeScanned
```

This sequence yaad hai to Camera ka practical + subjective dono handle
ho jayega.

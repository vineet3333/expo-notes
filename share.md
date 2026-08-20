# Expo SDK 54 --- Share (`expo-sharing`) --- Hinglish Notes

> **Exam Target:** Expo Go + Expo SDK 54\
> **Package:** `expo-sharing`\
> **SDK 54 recommended version:** `~14.0.8`

------------------------------------------------------------------------

# 1. `expo-sharing` kya hai?

`expo-sharing` Expo ka library hai jo app ko files ko **dusri apps ke
saath share** karne deta hai.

Example:

``` text
Your App
   ↓
Share File
   ↓
Android/iOS Share Sheet
   ↓
WhatsApp / Drive / Telegram / etc.
```

Simple words:

> `expo-sharing` = app ke local file ko compatible apps ke saath share
> karna.

------------------------------------------------------------------------

# 2. Installation

``` bash
npx expo install expo-sharing
```

SDK 54 ke liye approximately:

``` text
expo-sharing ~14.0.8
```

------------------------------------------------------------------------

# 3. Import

``` js
import * as Sharing from 'expo-sharing';
```

------------------------------------------------------------------------

# 4. Sharing ka Basic Flow

``` text
Have a local file
       ↓
Check sharing available?
       ↓
      YES
       ↓
shareAsync(fileUri)
       ↓
System Share Sheet
       ↓
User selects app
```

------------------------------------------------------------------------

# 5. Check Whether Sharing is Available

Main API:

``` js
Sharing.isAvailableAsync()
```

Example:

``` js
const available =
  await Sharing.isAvailableAsync();

console.log(available);
```

Result:

``` text
true
```

or:

``` text
false
```

Meaning:

> Current platform/device par sharing available hai ya nahi.

------------------------------------------------------------------------

# 6. Share a File

Main API:

``` js
Sharing.shareAsync()
```

Example:

``` js
await Sharing.shareAsync(
  fileUri
);
```

Yahan `fileUri` ek local file URI hona chahiye.

Example:

``` js
const fileUri =
  'file:///path/to/photo.jpg';

await Sharing.shareAsync(fileUri);
```

------------------------------------------------------------------------

# 7. Complete Simple Share Example

``` js
import * as Sharing from 'expo-sharing';

import {
  View,
  Button
} from 'react-native';

export default function App() {

  async function shareFile() {

    const available =
      await Sharing.isAvailableAsync();

    if (!available) {
      alert('Sharing not available');
      return;
    }

    await Sharing.shareAsync(
      'file:///path/to/file.pdf'
    );
  }

  return (
    <View>

      <Button
        title="Share File"
        onPress={shareFile}
      />

    </View>
  );
}
```

------------------------------------------------------------------------

# 8. Code Samjho

First:

``` js
const available =
  await Sharing.isAvailableAsync();
```

Check kar raha hai sharing supported hai ya nahi.

Then:

``` js
if (!available) {
  return;
}
```

Agar available nahi hai → stop.

Then:

``` js
await Sharing.shareAsync(fileUri);
```

File ko share sheet mein bhejta hai.

------------------------------------------------------------------------

# 9. What is a File URI?

File URI basically file ka location/reference hai.

Example:

``` text
file:///path/to/photo.jpg
```

Imagine:

``` text
Phone
 └── App cache
      └── photo.jpg
```

Us photo ka URI:

``` text
file:///.../photo.jpg
```

`shareAsync()` ko isi type ka local file URI diya ja sakta hai.

------------------------------------------------------------------------

# 10. Very Important --- `shareAsync()` is Mainly for Files

Remember:

``` js
Sharing.shareAsync(fileUri)
```

ka main purpose:

> **File share karna**

It is not the same as simply copying text to clipboard.

Compare:

### Clipboard

``` js
Clipboard.setStringAsync(
  'Hello'
);
```

Means:

``` text
Copy → Clipboard → Paste
```

### Sharing

``` js
Sharing.shareAsync(
  fileUri
);
```

Means:

``` text
File → Share Sheet → Other App
```

------------------------------------------------------------------------

# 11. Share Options

`shareAsync()` options ke saath bhi use ho sakta hai.

Concept:

``` js
await Sharing.shareAsync(
  fileUri,
  {
    mimeType: 'image/jpeg'
  }
);
```

Options platform ke according differ kar sakte hain.

------------------------------------------------------------------------

# 12. MIME Type

MIME type file ka format/type batata hai.

Examples:

``` text
image/jpeg
image/png
application/pdf
text/plain
video/mp4
```

Example:

``` js
await Sharing.shareAsync(
  fileUri,
  {
    mimeType: 'application/pdf'
  }
);
```

Meaning:

> File PDF hai.

------------------------------------------------------------------------

# 13. UTI on iOS

iOS sharing options mein `UTI` use ho sakta hai.

UTI:

``` text
Uniform Type Identifier
```

Example concept:

``` js
{
  UTI: 'public.jpeg'
}
```

Exam ke liye:

> Android par MIME type aur iOS par UTI file type information provide
> kar sakte hain.

------------------------------------------------------------------------

# 14. Dialog Title

Android sharing UI ke liye dialog title option bhi use kiya ja sakta
hai.

Example:

``` js
await Sharing.shareAsync(
  fileUri,
  {
    dialogTitle: 'Share Photo'
  }
);
```

Meaning:

> Share dialog ka title `"Share Photo"`.

------------------------------------------------------------------------

# 15. Important `shareAsync()` Options

Common concepts:

``` text
mimeType
dialogTitle
UTI
```

Example:

``` js
await Sharing.shareAsync(
  fileUri,
  {
    mimeType: 'image/jpeg',
    dialogTitle: 'Share Photo'
  }
);
```

------------------------------------------------------------------------

# 16. Share a Photo

Suppose camera se photo mila:

``` js
const photo =
  await cameraRef.current
    .takePictureAsync();
```

Photo URI:

``` js
photo.uri
```

Now share:

``` js
await Sharing.shareAsync(
  photo.uri
);
```

### Flow

``` text
Camera
  ↓
takePictureAsync()
  ↓
photo.uri
  ↓
Sharing.shareAsync()
  ↓
Share Sheet
```

This is an excellent **mini-project combination**.

------------------------------------------------------------------------

# 17. Camera + Sharing Example

``` js
async function takeAndShare() {

  const photo =
    await cameraRef.current
      .takePictureAsync();

  await Sharing.shareAsync(
    photo.uri
  );
}
```

Very simple:

> Photo lo → immediately share karo.

------------------------------------------------------------------------

# 18. Share a PDF

Suppose PDF URI:

``` js
const pdfUri =
  'file:///path/to/notes.pdf';
```

Share:

``` js
await Sharing.shareAsync(
  pdfUri,
  {
    mimeType:
      'application/pdf'
  }
);
```

------------------------------------------------------------------------

# 19. Share an Image

``` js
await Sharing.shareAsync(
  imageUri,
  {
    mimeType:
      'image/jpeg'
  }
);
```

------------------------------------------------------------------------

# 20. Share a Video

``` js
await Sharing.shareAsync(
  videoUri,
  {
    mimeType:
      'video/mp4'
  }
);
```

------------------------------------------------------------------------

# 21. `isAvailableAsync()` vs `shareAsync()`

Very important difference.

### `isAvailableAsync()`

``` js
Sharing.isAvailableAsync()
```

Checks:

> Sharing possible hai?

Returns:

``` text
true / false
```

### `shareAsync()`

``` js
Sharing.shareAsync(uri)
```

Actually:

> File sharing start karta hai.

------------------------------------------------------------------------

# 22. Sharing vs Clipboard

This is a likely MCQ/subjective difference.

  Clipboard            Sharing
  -------------------- --------------------
  Copy/paste           Send/share
  `expo-clipboard`     `expo-sharing`
  `setStringAsync()`   `shareAsync()`
  System clipboard     Share sheet
  Mainly copied data   Mainly local files

Example:

``` text
Clipboard:
Text → Clipboard → Paste
```

``` text
Sharing:
File → Share Sheet → Other App
```

------------------------------------------------------------------------

# 23. Sharing vs `Share` from React Native

React Native also has a built-in `Share` API.

But your Expo syllabus specifically has:

``` text
expo-sharing
```

So exam mein `expo-sharing` ke liye:

``` js
import * as Sharing from 'expo-sharing';
```

and:

``` js
Sharing.shareAsync()
```

yaad rakho.

------------------------------------------------------------------------

# 24. Web Limitation

Important SDK 54 point:

On web, `expo-sharing` browser ke Web Share API par depend karta hai.

Browser support limited ho sakta hai.

Most importantly:

> Local file URI sharing on web supported nahi hoti in the same way as
> Android/iOS.

So:

``` text
Android/iOS
→ Local file sharing

Web
→ Browser Web Share API limitations
```

------------------------------------------------------------------------

# 25. Local File Requirement

For normal `shareAsync()` usage, you should have a file URI that the
sharing mechanism can access.

Example:

``` js
await Sharing.shareAsync(
  photo.uri
);
```

Camera-generated local URI is a common use case.

------------------------------------------------------------------------

# 26. Share Options Example

``` js
async function sharePhoto() {

  const available =
    await Sharing.isAvailableAsync();

  if (!available) {
    alert('Sharing not available');
    return;
  }

  await Sharing.shareAsync(
    photoUri,
    {
      mimeType: 'image/jpeg',
      dialogTitle: 'Share Photo'
    }
  );
}
```

------------------------------------------------------------------------

# 27. Practical Mini Project

## Camera + Share App

Flow:

``` text
Open Camera
     ↓
Take Photo
     ↓
Get photo.uri
     ↓
Check Sharing
     ↓
Share Photo
```

Core code:

``` js
async function takeAndShare() {

  const photo =
    await cameraRef.current
      .takePictureAsync();

  const available =
    await Sharing.isAvailableAsync();

  if (!available) {
    return;
  }

  await Sharing.shareAsync(
    photo.uri
  );
}
```

This combines:

``` text
expo-camera
+
expo-sharing
```

Very useful for the mini-project section.

------------------------------------------------------------------------

# 28. Error Handling

A better app should handle errors:

``` js
async function shareFile() {

  try {

    const available =
      await Sharing.isAvailableAsync();

    if (!available) {
      alert('Sharing not available');
      return;
    }

    await Sharing.shareAsync(
      fileUri
    );

  } catch (error) {

    console.log(error);

  }
}
```

Simple pattern:

``` text
try
 ↓
check
 ↓
share
 ↓
catch error
```

------------------------------------------------------------------------

# 29. Important APIs --- Must Know

  API                            Purpose
  ------------------------------ ----------------------------
  `Sharing.isAvailableAsync()`   Check sharing availability
  `Sharing.shareAsync()`         Share a local file

That's the **core `expo-sharing` API**.

------------------------------------------------------------------------

# 30. Important Options

  Option          Purpose
  --------------- ----------------------------
  `mimeType`      File MIME type
  `dialogTitle`   Android share dialog title
  `UTI`           iOS file type identifier

------------------------------------------------------------------------

# 31. Likely Subjective Questions

## Q1. What is `expo-sharing`?

**Answer:**

`expo-sharing` is an Expo SDK library used to share local files from an
Expo/React Native application with other compatible applications using
the platform's sharing mechanism.

------------------------------------------------------------------------

## Q2. How do you share a file?

``` js
import * as Sharing from 'expo-sharing';

const available =
  await Sharing.isAvailableAsync();

if (available) {

  await Sharing.shareAsync(
    fileUri
  );

}
```

------------------------------------------------------------------------

## Q3. What is `isAvailableAsync()`?

It checks whether the sharing functionality is available on the current
platform/device.

It returns a boolean:

``` text
true / false
```

------------------------------------------------------------------------

## Q4. What is `shareAsync()`?

`shareAsync()` opens the platform sharing mechanism and shares the
specified local file URI with compatible apps.

------------------------------------------------------------------------

## Q5. What is MIME type?

MIME type identifies the type/format of a file.

Examples:

``` text
image/jpeg
image/png
application/pdf
video/mp4
```

------------------------------------------------------------------------

## Q6. Difference between Clipboard and Sharing.

**Clipboard** copy/paste ke liye hota hai.

**Sharing** file/data ko another compatible app ke saath share karne ke
liye hota hai.

------------------------------------------------------------------------

# 32. Objective / MCQ Gold

### 1. Sharing package?

`expo-sharing`

### 2. Installation?

``` text
npx expo install expo-sharing
```

### 3. Check sharing availability?

`isAvailableAsync()`

### 4. Share file?

`shareAsync()`

### 5. Main input of `shareAsync()`?

A local file URI.

### 6. MIME type example?

``` text
image/jpeg
```

### 7. PDF MIME type?

``` text
application/pdf
```

### 8. Video MIME type?

``` text
video/mp4
```

### 9. iOS file type option?

`UTI`

### 10. Android dialog title option?

`dialogTitle`

### 11. Is `expo-sharing` same as clipboard?

**No.**

### 12. SDK 54 package version?

`~14.0.8`

### 13. Can `shareAsync()` share a local file URI?

**Yes.**

### 14. Is web sharing identical to Android/iOS?

**No.** Browser/Web Share API limitations apply.

------------------------------------------------------------------------

# 33. Five Must-Know Codes

## 1. Check Availability

``` js
const available =
  await Sharing.isAvailableAsync();

console.log(available);
```

## 2. Share File

``` js
await Sharing.shareAsync(
  fileUri
);
```

## 3. Share PDF

``` js
await Sharing.shareAsync(
  pdfUri,
  {
    mimeType:
      'application/pdf'
  }
);
```

## 4. Share Image

``` js
await Sharing.shareAsync(
  imageUri,
  {
    mimeType:
      'image/jpeg'
  }
);
```

## 5. Camera + Share

``` js
const photo =
  await cameraRef.current
    .takePictureAsync();

await Sharing.shareAsync(
  photo.uri
);
```

------------------------------------------------------------------------

# 34. Last-Minute Share Cheat Sheet

``` text
PACKAGE
expo-sharing

INSTALL
npx expo install expo-sharing

CHECK
isAvailableAsync()

SHARE
shareAsync()

INPUT
Local file URI

OPTIONS
mimeType
dialogTitle
UTI

PDF
application/pdf

IMAGE
image/jpeg
image/png

VIDEO
video/mp4

SDK 54
~14.0.8
```

------------------------------------------------------------------------

# 35. One-Line Memory Trick

Remember:

> **CHECK → URI → SHARE**

``` text
isAvailableAsync()
       ↓
   fileUri
       ↓
shareAsync(fileUri)
       ↓
 Share Sheet
```

And remember:

> **Clipboard = Copy/Paste, Sharing = Send File.**

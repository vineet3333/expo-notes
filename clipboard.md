# Expo SDK 54 --- Clipboard (`expo-clipboard`) --- Hinglish Notes

> **Exam Target:** Expo Go + Expo SDK 54\
> **Package:** `expo-clipboard`\
> **SDK 54 recommended version:** `~8.0.8`

------------------------------------------------------------------------

# 1. `expo-clipboard` kya hai?

`expo-clipboard` Expo ka library hai jo app ko device ke system
clipboard ke saath interact karne deta hai.

Clipboard ka simple meaning:

``` text
Copy
  ↓
Clipboard
  ↓
Paste
```

Isse hum:

-   Text copy kar sakte hain
-   Clipboard se text read kar sakte hain
-   URL copy/read kar sakte hain
-   Images ke saath clipboard operations kar sakte hain
-   Check kar sakte hain ki clipboard mein text/image available hai ya
    nahi

------------------------------------------------------------------------

# 2. Installation

``` bash
npx expo install expo-clipboard
```

SDK 54 ke liye approximately:

``` text
expo-clipboard ~8.0.8
```

------------------------------------------------------------------------

# 3. Import

``` js
import * as Clipboard from 'expo-clipboard';
```

------------------------------------------------------------------------

# 4. Clipboard ka Basic Flow

``` text
             Clipboard
                 |
        +--------+--------+
        |                 |
       Copy              Read
        |                 |
setStringAsync()    getStringAsync()
        |                 |
        +--------+--------+
                 |
              Text
```

------------------------------------------------------------------------

# 5. Copy Text

Main API:

``` js
Clipboard.setStringAsync()
```

Example:

``` js
await Clipboard.setStringAsync(
  'Hello Expo'
);
```

Meaning:

> `'Hello Expo'` clipboard mein copy ho jayega.

------------------------------------------------------------------------

# 6. Read Clipboard Text

Main API:

``` js
Clipboard.getStringAsync()
```

Example:

``` js
const text =
  await Clipboard.getStringAsync();

console.log(text);
```

Meaning:

> Clipboard mein currently stored text read karo.

------------------------------------------------------------------------

# 7. Complete Simple Copy/Paste App

Ye **must-know exam code** hai:

``` js
import * as Clipboard from 'expo-clipboard';

import {
  View,
  Button,
  Text
} from 'react-native';

import { useState } from 'react';

export default function App() {

  const [text, setText] =
    useState('');

  async function copyText() {

    await Clipboard.setStringAsync(
      'Hello Expo'
    );

    alert('Copied!');
  }

  async function pasteText() {

    const value =
      await Clipboard.getStringAsync();

    setText(value);
  }

  return (
    <View>

      <Button
        title="Copy"
        onPress={copyText}
      />

      <Button
        title="Paste"
        onPress={pasteText}
      />

      <Text>
        {text}
      </Text>

    </View>
  );
}
```

------------------------------------------------------------------------

# 8. Code Samjho

Copy:

``` js
await Clipboard.setStringAsync(
  'Hello Expo'
);
```

System clipboard mein text store ho gaya.

Paste:

``` js
const value =
  await Clipboard.getStringAsync();
```

Clipboard se text mil gaya.

Then:

``` js
setText(value);
```

Screen par show kar diya.

------------------------------------------------------------------------

# 9. Important Text APIs

## Set text

``` js
Clipboard.setStringAsync()
```

Purpose:

> Clipboard mein text put/copy karna.

------------------------------------------------------------------------

## Get text

``` js
Clipboard.getStringAsync()
```

Purpose:

> Clipboard se text read karna.

------------------------------------------------------------------------

## Check text

``` js
Clipboard.hasStringAsync()
```

Purpose:

> Check karna ki clipboard mein text available hai ya nahi.

Example:

``` js
const hasText =
  await Clipboard.hasStringAsync();

console.log(hasText);
```

Result:

``` text
true
```

or:

``` text
false
```

------------------------------------------------------------------------

# 10. `hasStringAsync()`

Example:

``` js
const exists =
  await Clipboard.hasStringAsync();

if (exists) {
  console.log(
    'Clipboard has text'
  );
} else {
  console.log(
    'No text in clipboard'
  );
}
```

### Simple meaning

``` text
hasStringAsync()
        ↓
Clipboard mein text hai?
      ↙     ↘
    YES      NO
```

------------------------------------------------------------------------

# 11. Copy URL

Clipboard mein URL bhi string ke form mein store kar sakte hain.

``` js
await Clipboard.setStringAsync(
  'https://example.com'
);
```

Read:

``` js
const url =
  await Clipboard.getStringAsync();

console.log(url);
```

Basically URL bhi text/string hai.

------------------------------------------------------------------------

# 12. Clipboard URL API

Expo Clipboard SDK mein URL-specific operations bhi available hain.

Example concept:

``` js
await Clipboard.setUrlAsync(
  'https://example.com'
);
```

Read:

``` js
const url =
  await Clipboard.getUrlAsync();

console.log(url);
```

**Exam tip:**

Text ke liye:

``` text
setStringAsync()
getStringAsync()
```

URL ke liye:

``` text
setUrlAsync()
getUrlAsync()
```

------------------------------------------------------------------------

# 13. Check URL

URL available hai ya nahi check karne ke liye:

``` js
const exists =
  await Clipboard.hasUrlAsync();

console.log(exists);
```

Result:

``` text
true / false
```

------------------------------------------------------------------------

# 14. Image Clipboard

Clipboard sirf text ke liye nahi hai.

SDK 54 mein image clipboard APIs bhi available hain.

Conceptually:

``` text
Text
Image
URL
```

clipboard operations ke saath use kiye ja sakte hain.

------------------------------------------------------------------------

# 15. Check Image

``` js
const exists =
  await Clipboard.hasImageAsync();

console.log(exists);
```

Result:

``` text
true
false
```

------------------------------------------------------------------------

# 16. Get Image

``` js
const image =
  await Clipboard.getImageAsync();

console.log(image);
```

Image clipboard data available ho to image information mil sakti hai.

------------------------------------------------------------------------

# 17. Set Image

Image clipboard operation ke liye:

``` js
await Clipboard.setImageAsync(
  imageData
);
```

Exact image data format platform/use-case par depend karta hai.

Exam ke liye API name yaad rakho:

``` text
setImageAsync()
getImageAsync()
hasImageAsync()
```

------------------------------------------------------------------------

# 18. Clipboard APIs --- Full Table

  API                  Purpose
  -------------------- ---------------
  `setStringAsync()`   Text copy
  `getStringAsync()`   Text read
  `hasStringAsync()`   Text exists?
  `setUrlAsync()`      URL copy
  `getUrlAsync()`      URL read
  `hasUrlAsync()`      URL exists?
  `setImageAsync()`    Image copy
  `getImageAsync()`    Image read
  `hasImageAsync()`    Image exists?

------------------------------------------------------------------------

# 19. Text vs URL

Remember:

``` text
TEXT
setStringAsync()
getStringAsync()
hasStringAsync()
```

``` text
URL
setUrlAsync()
getUrlAsync()
hasUrlAsync()
```

------------------------------------------------------------------------

# 20. Text vs Image

``` text
TEXT
setStringAsync()
getStringAsync()
hasStringAsync()
```

``` text
IMAGE
setImageAsync()
getImageAsync()
hasImageAsync()
```

------------------------------------------------------------------------

# 21. Practical Example --- Copy Student ID

Suppose app mein student ID hai:

``` text
CSE12345
```

Copy:

``` js
async function copyId() {

  await Clipboard.setStringAsync(
    'CSE12345'
  );

  alert('Student ID copied');
}
```

Button:

``` js
<Button
  title="Copy Student ID"
  onPress={copyId}
/>
```

------------------------------------------------------------------------

# 22. Practical Example --- Paste

``` js
async function pasteText() {

  const value =
    await Clipboard.getStringAsync();

  console.log(value);
}
```

------------------------------------------------------------------------

# 23. Practical Example --- Check Before Reading

``` js
async function readClipboard() {

  const exists =
    await Clipboard.hasStringAsync();

  if (!exists) {
    alert('No text in clipboard');
    return;
  }

  const text =
    await Clipboard.getStringAsync();

  console.log(text);
}
```

This is a good coding answer because you first check whether data
exists.

------------------------------------------------------------------------

# 24. Clipboard and React State

Clipboard khud React state nahi hai.

Wrong mental model:

``` text
Clipboard = useState
```

Correct:

``` text
Clipboard
   ↓
System-level shared data
```

React state:

``` text
useState
   ↓
App UI state
```

Example:

``` js
const [text, setText] =
  useState('');
```

Clipboard:

``` js
await Clipboard.setStringAsync(
  text
);
```

------------------------------------------------------------------------

# 25. Copy User Input

Suppose user ne TextInput mein text type kiya.

``` js
const [text, setText] =
  useState('');
```

Copy:

``` js
async function copy() {

  await Clipboard.setStringAsync(
    text
  );

}
```

This is a very practical use case.

------------------------------------------------------------------------

# 26. Complete Copy User Input Example

``` js
import * as Clipboard from 'expo-clipboard';

import {
  View,
  TextInput,
  Button
} from 'react-native';

import { useState } from 'react';

export default function App() {

  const [text, setText] =
    useState('');

  async function copy() {

    await Clipboard.setStringAsync(
      text
    );

    alert('Copied');
  }

  return (
    <View>

      <TextInput
        placeholder="Enter text"
        value={text}
        onChangeText={setText}
      />

      <Button
        title="Copy"
        onPress={copy}
      />

    </View>
  );
}
```

------------------------------------------------------------------------

# 27. Clipboard Security / Privacy

Clipboard system-level shared data hota hai.

Isliye:

-   Sensitive data unnecessarily clipboard mein mat rakho
-   Passwords/tokens copy karna avoid karo where possible
-   Clipboard data read karne se pehle app ka purpose clear hona chahiye

Exam answer mein privacy point likhna useful hai.

------------------------------------------------------------------------

# 28. Platform Considerations

Clipboard behavior platform ke according differ kar sakta hai.

For example:

``` text
Android
iOS
Web
```

sabke clipboard behavior exactly same nahi hote.

Expo API abstraction provide karta hai, but browser/mobile OS
restrictions still apply.

------------------------------------------------------------------------

# 29. Common Mistakes

## Mistake 1

Wrong:

``` js
Clipboard.setString(
  'Hello'
);
```

SDK 54 ke modern async API ke liye use:

``` js
Clipboard.setStringAsync(
  'Hello'
);
```

------------------------------------------------------------------------

## Mistake 2

Wrong:

``` js
const text =
  Clipboard.getStringAsync();
```

Technically Promise milta hai.

Correct:

``` js
const text =
  await Clipboard.getStringAsync();
```

Inside async function.

------------------------------------------------------------------------

## Mistake 3

Permission jaisi flow samajhna:

Clipboard text operations ke liye camera/location jaisi runtime
permission flow assume mat karo.

Clipboard API ka main focus:

``` text
set / get / has
```

------------------------------------------------------------------------

# 30. Clipboard vs Contacts

Don't confuse these.

### Clipboard

``` text
expo-clipboard
```

System copied data.

### Contacts

``` text
expo-contacts
```

Phone contact database.

------------------------------------------------------------------------

# 31. Clipboard vs Share

Very important difference.

### Clipboard

``` text
Copy
   ↓
Clipboard
   ↓
Paste
```

### Sharing

``` text
App
 ↓
Share sheet
 ↓
WhatsApp / Drive / etc.
```

Clipboard ka purpose copy/paste hai.

Sharing ka purpose data/file ko another app ke saath share karna hai.

------------------------------------------------------------------------

# 32. Likely Subjective Questions

## Q1. What is `expo-clipboard`?

**Answer:**

`expo-clipboard` is an Expo SDK library used to interact with the system
clipboard. It allows applications to copy and read text and also
provides APIs for clipboard URLs and images.

------------------------------------------------------------------------

## Q2. How do you copy text?

``` js
await Clipboard.setStringAsync(
  'Hello Expo'
);
```

------------------------------------------------------------------------

## Q3. How do you read clipboard text?

``` js
const text =
  await Clipboard.getStringAsync();

console.log(text);
```

------------------------------------------------------------------------

## Q4. How do you check whether clipboard contains text?

``` js
const exists =
  await Clipboard.hasStringAsync();

console.log(exists);
```

------------------------------------------------------------------------

## Q5. What is the difference between `setStringAsync()` and `getStringAsync()`?

``` text
setStringAsync()
→ Clipboard mein text store/copy karta hai.

getStringAsync()
→ Clipboard se text read karta hai.
```

------------------------------------------------------------------------

## Q6. What is `hasStringAsync()`?

It checks whether the clipboard currently contains string/text data and
returns a boolean.

------------------------------------------------------------------------

## Q7. Name the main Clipboard operations.

``` text
Text:
setStringAsync()
getStringAsync()
hasStringAsync()

URL:
setUrlAsync()
getUrlAsync()
hasUrlAsync()

Image:
setImageAsync()
getImageAsync()
hasImageAsync()
```

------------------------------------------------------------------------

# 33. Objective / MCQ Gold

### 1. Clipboard package?

`expo-clipboard`

### 2. Installation?

``` text
npx expo install expo-clipboard
```

### 3. Copy text?

`setStringAsync()`

### 4. Read text?

`getStringAsync()`

### 5. Check text?

`hasStringAsync()`

### 6. Copy URL?

`setUrlAsync()`

### 7. Read URL?

`getUrlAsync()`

### 8. Check URL?

`hasUrlAsync()`

### 9. Copy image?

`setImageAsync()`

### 10. Read image?

`getImageAsync()`

### 11. Check image?

`hasImageAsync()`

### 12. SDK 54 package version?

`~8.0.8`

### 13. Is clipboard same as sharing?

**No.**

### 14. `getStringAsync()` returns immediately?

No. It is async, so use `await` inside an async function.

------------------------------------------------------------------------

# 34. Five Must-Know Codes

## 1. Copy

``` js
await Clipboard.setStringAsync(
  'Hello Expo'
);
```

## 2. Paste

``` js
const text =
  await Clipboard.getStringAsync();

console.log(text);
```

## 3. Check Text

``` js
const exists =
  await Clipboard.hasStringAsync();

console.log(exists);
```

## 4. URL

``` js
await Clipboard.setUrlAsync(
  'https://example.com'
);
```

Read:

``` js
const url =
  await Clipboard.getUrlAsync();
```

## 5. Image

``` js
await Clipboard.setImageAsync(
  imageData
);
```

Read:

``` js
const image =
  await Clipboard.getImageAsync();
```

------------------------------------------------------------------------

# 35. Last-Minute Clipboard Cheat Sheet

``` text
PACKAGE
expo-clipboard

INSTALL
npx expo install expo-clipboard

TEXT COPY
setStringAsync()

TEXT READ
getStringAsync()

TEXT CHECK
hasStringAsync()

URL COPY
setUrlAsync()

URL READ
getUrlAsync()

URL CHECK
hasUrlAsync()

IMAGE COPY
setImageAsync()

IMAGE READ
getImageAsync()

IMAGE CHECK
hasImageAsync()

SDK 54
~8.0.8
```

------------------------------------------------------------------------

# 36. One-Line Memory Trick

Remember:

> **SET → GET → HAS**

For text:

``` text
setStringAsync()
getStringAsync()
hasStringAsync()
```

For URL:

``` text
setUrlAsync()
getUrlAsync()
hasUrlAsync()
```

For image:

``` text
setImageAsync()
getImageAsync()
hasImageAsync()
```

That's the whole Clipboard API pattern.

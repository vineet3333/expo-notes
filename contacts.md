# Expo SDK 54 --- Contacts (`expo-contacts`) --- Hinglish Notes

> **Exam Target:** Expo Go + Expo SDK 54\
> **Package:** `expo-contacts`\
> **SDK 54 recommended version:** `~15.0.11`

------------------------------------------------------------------------

# 1. `expo-contacts` kya hai?

`expo-contacts` Expo ka library hai jo app ko device ke contacts access
karne deta hai.

Isse hum:

-   Contacts read kar sakte hain
-   Contact name, phone number, email etc. access kar sakte hain
-   Contact search/filter kar sakte hain
-   Specific contact ka data retrieve kar sakte hain
-   Native contact picker open kar sakte hain
-   Contacts create/update/delete jaise operations perform kar sakte
    hain, subject to platform permissions

Simple words:

> `expo-contacts` = React Native app se phone ke Contacts ko access
> karne ka Expo module.

------------------------------------------------------------------------

# 2. Installation

``` bash
npx expo install expo-contacts
```

SDK 54 ke liye approximately:

``` text
expo-contacts ~15.0.11
```

------------------------------------------------------------------------

# 3. Import

``` js
import * as Contacts from 'expo-contacts';
```

------------------------------------------------------------------------

# 4. Contacts ka Basic Flow

``` text
          expo-contacts
                ↓
       Request permission
                ↓
       Permission granted?
          ↙          ↘
        YES           NO
         ↓             ↓
   Get contacts      Stop / Explain
         ↓
     Contact data
```

**Important:** Contacts private user data hain, isliye permission
required hoti hai.

------------------------------------------------------------------------

# 5. Contact Permission

Permission request:

``` js
const { status } =
  await Contacts.requestPermissionsAsync();
```

Check:

``` js
if (status !== 'granted') {
  console.log('Permission denied');
  return;
}
```

### Permission states

Generally:

``` text
granted
denied
undetermined
```

  Status           Meaning
  ---------------- ------------------------------------
  `granted`        User ne contacts access allow kiya
  `denied`         User ne reject kiya
  `undetermined`   User ne abhi decision nahi liya

------------------------------------------------------------------------

# 6. Get Contacts

Permission ke baad:

``` js
const { data } =
  await Contacts.getContactsAsync();
```

`data` contacts ka array hota hai.

Example:

``` js
console.log(data);
```

Conceptually:

``` js
[
  {
    id: '1',
    name: 'Rahul',
    firstName: 'Rahul'
  },
  {
    id: '2',
    name: 'Aman',
    firstName: 'Aman'
  }
]
```

------------------------------------------------------------------------

# 7. Complete Basic Contacts Program

Ye **must-know exam code** hai:

``` js
import * as Contacts from 'expo-contacts';

import {
  View,
  Button,
  Text
} from 'react-native';

import { useState } from 'react';

export default function App() {

  const [contacts, setContacts] =
    useState([]);

  async function getContacts() {

    const { status } =
      await Contacts
        .requestPermissionsAsync();

    if (status !== 'granted') {
      alert('Permission denied');
      return;
    }

    const { data } =
      await Contacts.getContactsAsync();

    setContacts(data);
  }

  return (
    <View>

      <Button
        title="Get Contacts"
        onPress={getContacts}
      />

      {contacts.map(contact => (
        <Text key={contact.id}>
          {contact.name}
        </Text>
      ))}

    </View>
  );
}
```

------------------------------------------------------------------------

# 8. Code Samjho

Permission:

``` js
const { status } =
  await Contacts.requestPermissionsAsync();
```

Contacts permission maangta hai.

Check:

``` js
if (status !== 'granted') {
  return;
}
```

Permission nahi mili → contacts access nahi karna.

Get data:

``` js
const { data } =
  await Contacts.getContactsAsync();
```

Contacts array milta hai.

Display:

``` js
contacts.map(contact => (
  <Text key={contact.id}>
    {contact.name}
  </Text>
))
```

Har contact ka naam screen par show hota hai.

------------------------------------------------------------------------

# 9. `getContactsAsync()`

Main API:

``` js
Contacts.getContactsAsync()
```

Purpose:

> Device ke contacts retrieve karna.

Basic:

``` js
const { data } =
  await Contacts.getContactsAsync();
```

------------------------------------------------------------------------

# 10. Contact Fields

Ek contact mein different information ho sakti hai.

Important fields:

``` text
id
name
firstName
lastName
phoneNumbers
emails
addresses
birthday
company
jobTitle
image
```

Example:

``` js
console.log(contact.name);
console.log(contact.phoneNumbers);
console.log(contact.emails);
```

------------------------------------------------------------------------

# 11. `Contacts.Fields`

Aap specify kar sakte ho ki contact ke kaunse fields chahiye.

Example:

``` js
const { data } =
  await Contacts.getContactsAsync({
    fields: [
      Contacts.Fields.PhoneNumbers
    ]
  });
```

Agar emails bhi chahiye:

``` js
const { data } =
  await Contacts.getContactsAsync({
    fields: [
      Contacts.Fields.PhoneNumbers,
      Contacts.Fields.Emails
    ]
  });
```

### Why fields specify karein?

Agar hume sirf phone numbers chahiye, to unnecessary contact information
request karne ki zarurat nahi.

------------------------------------------------------------------------

# 12. Important `Contacts.Fields`

Examples:

``` text
Contacts.Fields.PhoneNumbers
Contacts.Fields.Emails
Contacts.Fields.Addresses
Contacts.Fields.Birthday
Contacts.Fields.Company
Contacts.Fields.JobTitle
Contacts.Fields.Image
```

Exam mein exact supported fields ke examples yaad rakhna enough hai.

------------------------------------------------------------------------

# 13. Get Contacts with Phone Numbers

``` js
const { data } =
  await Contacts.getContactsAsync({
    fields: [
      Contacts.Fields.PhoneNumbers
    ]
  });
```

Then:

``` js
console.log(
  data[0].phoneNumbers
);
```

------------------------------------------------------------------------

# 14. Phone Number Read Karna

Contact:

``` js
const contact = data[0];
```

Phone numbers:

``` js
console.log(
  contact.phoneNumbers
);
```

Conceptually:

``` js
[
  {
    number: '9876543210',
    label: 'mobile'
  }
]
```

Agar first number chahiye:

``` js
console.log(
  contact.phoneNumbers?.[0]?.number
);
```

`?.` optional chaining hai, jo missing data ke case mein crash hone se
bachata hai.

------------------------------------------------------------------------

# 15. Email Read Karna

Request:

``` js
const { data } =
  await Contacts.getContactsAsync({
    fields: [
      Contacts.Fields.Emails
    ]
  });
```

Read:

``` js
console.log(
  data[0].emails
);
```

First email:

``` js
console.log(
  data[0].emails?.[0]?.email
);
```

------------------------------------------------------------------------

# 16. Search / Filter Contacts

`getContactsAsync()` query options ke through contacts ko filter kiya ja
sakta hai.

Example name filter:

``` js
const { data } =
  await Contacts.getContactsAsync({
    name: 'Rahul'
  });
```

Meaning:

> Rahul naam se matching contacts retrieve karne ki request.

------------------------------------------------------------------------

# 17. Pagination

Agar phone mein bahut saare contacts hain, to ek saath sab contacts load
karna ideal nahi ho sakta.

Expo Contacts API pagination options provide karti hai.

Important concepts:

``` text
pageSize
pageOffset
```

Example:

``` js
const { data } =
  await Contacts.getContactsAsync({
    pageSize: 20,
    pageOffset: 0
  });
```

Meaning:

> First page mein approximately 20 contacts.

Next page:

``` js
const { data } =
  await Contacts.getContactsAsync({
    pageSize: 20,
    pageOffset: 20
  });
```

------------------------------------------------------------------------

# 18. Why Pagination?

Suppose:

``` text
10 contacts
```

Easy.

But:

``` text
10,000 contacts
```

Ek saath load karna inefficient ho sakta hai.

Pagination:

``` text
Contacts
 ↓
Page 1 → 20
Page 2 → 20
Page 3 → 20
...
```

------------------------------------------------------------------------

# 19. Contact Picker

Agar hume poori contact list app mein load nahi karni, user ko native
contact picker dikha sakte hain.

API:

``` js
Contacts.presentContactPickerAsync()
```

Example:

``` js
const contact =
  await Contacts.presentContactPickerAsync();

console.log(contact);
```

Flow:

``` text
Button
  ↓
Native Contacts Picker
  ↓
User selects contact
  ↓
Selected contact returned
```

------------------------------------------------------------------------

# 20. Contact Picker Example

``` js
import * as Contacts from 'expo-contacts';

import {
  View,
  Button,
  Text
} from 'react-native';

import { useState } from 'react';

export default function App() {

  const [name, setName] =
    useState('');

  async function pickContact() {

    const contact =
      await Contacts
        .presentContactPickerAsync();

    if (contact) {
      setName(contact.name);
    }
  }

  return (
    <View>

      <Button
        title="Pick Contact"
        onPress={pickContact}
      />

      <Text>
        {name}
      </Text>

    </View>
  );
}
```

------------------------------------------------------------------------

# 21. Why Use Contact Picker?

Compare:

### `getContactsAsync()`

``` text
App
 ↓
Read contacts
 ↓
App displays list
```

### `presentContactPickerAsync()`

``` text
App
 ↓
Native contact picker
 ↓
User chooses one
 ↓
Selected contact
```

If app ko sirf **one contact select** karwana hai, picker convenient
hai.

------------------------------------------------------------------------

# 22. Add a Contact

Contacts API contact create karne ke liye methods provide karti hai.

Basic concept:

``` js
const contact = {
  [Contacts.Fields.FirstName]: 'Rahul',
  [Contacts.Fields.PhoneNumbers]: [
    {
      number: '9876543210',
      label: 'mobile'
    }
  ]
};

const id =
  await Contacts.addContactAsync(contact);

console.log(id);
```

**Important:** Contact writing operations platform permissions par
depend karte hain.

------------------------------------------------------------------------

# 23. Contact Update

Existing contact update karne ke liye:

``` js
await Contacts.updateContactAsync(
  contact
);
```

Contact object mein existing contact ka `id` important hota hai.

Concept:

``` text
Existing Contact
      ↓
Change fields
      ↓
updateContactAsync()
      ↓
Updated Contact
```

------------------------------------------------------------------------

# 24. Delete Contact

Contact delete karne ke liye:

``` js
await Contacts.removeContactAsync(
  contactId
);
```

Example:

``` js
await Contacts.removeContactAsync(
  '123'
);
```

**Important:** Real device data modify hota hai, so
permission/confirmation handling carefully karni chahiye.

------------------------------------------------------------------------

# 25. Contact CRUD

Contacts ke CRUD operations ko yaad rakho:

``` text
C → Create
R → Read
U → Update
D → Delete
```

Expo Contacts:

``` text
Create → addContactAsync()
Read   → getContactsAsync()
Update → updateContactAsync()
Delete → removeContactAsync()
```

This is a very useful subjective answer.

------------------------------------------------------------------------

# 26. Contact Image

Contact ke saath image information bhi available ho sakti hai.

Field:

``` js
Contacts.Fields.Image
```

Example:

``` js
const { data } =
  await Contacts.getContactsAsync({
    fields: [
      Contacts.Fields.Image
    ]
  });
```

------------------------------------------------------------------------

# 27. Birthday

Birthday field request:

``` js
const { data } =
  await Contacts.getContactsAsync({
    fields: [
      Contacts.Fields.Birthday
    ]
  });
```

Read:

``` js
console.log(
  data[0].birthday
);
```

------------------------------------------------------------------------

# 28. Company and Job Title

Company:

``` js
Contacts.Fields.Company
```

Job:

``` js
Contacts.Fields.JobTitle
```

Example:

``` js
const { data } =
  await Contacts.getContactsAsync({
    fields: [
      Contacts.Fields.Company,
      Contacts.Fields.JobTitle
    ]
  });
```

------------------------------------------------------------------------

# 29. Addresses

Request:

``` js
const { data } =
  await Contacts.getContactsAsync({
    fields: [
      Contacts.Fields.Addresses
    ]
  });
```

Then:

``` js
console.log(
  data[0].addresses
);
```

------------------------------------------------------------------------

# 30. Permission Check vs Request

Request:

``` js
Contacts.requestPermissionsAsync()
```

Current permission check:

``` js
Contacts.getPermissionsAsync()
```

Difference:

``` text
getPermissionsAsync()
→ Current status check

requestPermissionsAsync()
→ User se permission maango
```

------------------------------------------------------------------------

# 31. Simple Permission Pattern

``` js
const permission =
  await Contacts.getPermissionsAsync();

if (permission.status === 'granted') {

  console.log(
    'Already allowed'
  );

} else {

  const result =
    await Contacts
      .requestPermissionsAsync();

  console.log(result.status);
}
```

------------------------------------------------------------------------

# 32. Android Expo Go Important Point

SDK 54 docs ke according, Android Expo Go mein contact writing ke liye
required `WRITE_CONTACTS` permission available nahi hoti.

Therefore:

> `addContactAsync()` jaise write operations ke liye Android par
> development build ki requirement ho sakti hai.

Reading contacts aur writing contacts ko same mat samajhna.

**Exam trap:**

``` text
Read contacts
→ Supported use case

Write contacts in Android Expo Go
→ Restrictions / development build needed
```

------------------------------------------------------------------------

# 33. Contact Data Privacy

Contacts sensitive personal data hote hain.

Good app design:

``` text
Request permission
      ↓
Explain why
      ↓
Access only required data
      ↓
Don't unnecessarily store/share contacts
```

Exam mein privacy point likhna answer ko better bana sakta hai.

------------------------------------------------------------------------

# 34. Complete Contact List Example

``` js
import * as Contacts from 'expo-contacts';

import {
  View,
  Text,
  Button
} from 'react-native';

import { useState } from 'react';

export default function App() {

  const [contacts, setContacts] =
    useState([]);

  async function loadContacts() {

    const { status } =
      await Contacts
        .requestPermissionsAsync();

    if (status !== 'granted') {
      alert('Contacts permission denied');
      return;
    }

    const { data } =
      await Contacts.getContactsAsync({
        fields: [
          Contacts.Fields.PhoneNumbers
        ]
      });

    setContacts(data);
  }

  return (
    <View>

      <Button
        title="Load Contacts"
        onPress={loadContacts}
      />

      {contacts.map(contact => (

        <View key={contact.id}>

          <Text>
            Name: {contact.name}
          </Text>

          <Text>
            Phone:
            {contact.phoneNumbers?.[0]?.number}
          </Text>

        </View>

      ))}

    </View>
  );
}
```

------------------------------------------------------------------------

# 35. Important APIs --- Must Know

  API                             Purpose
  ------------------------------- ----------------------------
  `requestPermissionsAsync()`     Contact permission request
  `getPermissionsAsync()`         Check permission
  `getContactsAsync()`            Read contacts
  `presentContactPickerAsync()`   Native contact picker
  `addContactAsync()`             Create contact
  `updateContactAsync()`          Update contact
  `removeContactAsync()`          Delete contact

------------------------------------------------------------------------

# 36. Important Contact Fields

``` text
id
name
firstName
lastName
phoneNumbers
emails
addresses
birthday
company
jobTitle
image
```

Important field constants:

``` text
Contacts.Fields.PhoneNumbers
Contacts.Fields.Emails
Contacts.Fields.Addresses
Contacts.Fields.Birthday
Contacts.Fields.Company
Contacts.Fields.JobTitle
Contacts.Fields.Image
```

------------------------------------------------------------------------

# 37. Likely Subjective Questions

## Q1. What is `expo-contacts`?

**Answer:**

`expo-contacts` is an Expo SDK library used to access and manage
contacts stored on a device. It provides APIs for requesting
permissions, reading contacts, selecting contacts using a native picker,
and performing contact management operations such as adding, updating
and removing contacts.

------------------------------------------------------------------------

## Q2. Explain how to read contacts.

Steps:

``` text
Request permission
      ↓
Check status
      ↓
getContactsAsync()
      ↓
Read data array
```

Code:

``` js
const { status } =
  await Contacts.requestPermissionsAsync();

if (status !== 'granted') {
  return;
}

const { data } =
  await Contacts.getContactsAsync();

console.log(data);
```

------------------------------------------------------------------------

## Q3. What is `presentContactPickerAsync()`?

It opens the device's native contact picker and allows the user to
select a contact.

``` js
const contact =
  await Contacts.presentContactPickerAsync();
```

------------------------------------------------------------------------

## Q4. Explain contact CRUD operations.

``` text
Create → addContactAsync()
Read   → getContactsAsync()
Update → updateContactAsync()
Delete → removeContactAsync()
```

------------------------------------------------------------------------

## Q5. Why are fields specified in `getContactsAsync()`?

Fields allow the app to request only the contact information it needs,
such as phone numbers or emails.

Example:

``` js
const { data } =
  await Contacts.getContactsAsync({
    fields: [
      Contacts.Fields.PhoneNumbers
    ]
  });
```

------------------------------------------------------------------------

# 38. Objective / MCQ Gold

### 1. Contacts package?

`expo-contacts`

### 2. Installation?

``` text
npx expo install expo-contacts
```

### 3. Permission request?

`requestPermissionsAsync()`

### 4. Check permission?

`getPermissionsAsync()`

### 5. Read contacts?

`getContactsAsync()`

### 6. Native contact picker?

`presentContactPickerAsync()`

### 7. Add contact?

`addContactAsync()`

### 8. Update contact?

`updateContactAsync()`

### 9. Delete contact?

`removeContactAsync()`

### 10. Phone number field?

`Contacts.Fields.PhoneNumbers`

### 11. Email field?

`Contacts.Fields.Emails`

### 12. Address field?

`Contacts.Fields.Addresses`

### 13. Birthday field?

`Contacts.Fields.Birthday`

### 14. Company field?

`Contacts.Fields.Company`

### 15. Job title field?

`Contacts.Fields.JobTitle`

### 16. Contact image field?

`Contacts.Fields.Image`

### 17. Contacts data generally returned in?

`data` array

### 18. Contact unique identifier?

`id`

### 19. SDK 54 package version?

`~15.0.11`

------------------------------------------------------------------------

# 39. Five Must-Know Codes

## 1. Permission

``` js
const { status } =
  await Contacts.requestPermissionsAsync();

if (status !== 'granted') {
  return;
}
```

## 2. Read Contacts

``` js
const { data } =
  await Contacts.getContactsAsync();

console.log(data);
```

## 3. Read Phone Numbers

``` js
const { data } =
  await Contacts.getContactsAsync({
    fields: [
      Contacts.Fields.PhoneNumbers
    ]
  });
```

## 4. Contact Picker

``` js
const contact =
  await Contacts
    .presentContactPickerAsync();

console.log(contact);
```

## 5. CRUD

``` text
addContactAsync()
getContactsAsync()
updateContactAsync()
removeContactAsync()
```

------------------------------------------------------------------------

# 40. Last-Minute Contact Cheat Sheet

``` text
PACKAGE
expo-contacts

INSTALL
npx expo install expo-contacts

PERMISSION REQUEST
requestPermissionsAsync()

PERMISSION CHECK
getPermissionsAsync()

READ
getContactsAsync()

PICK ONE
presentContactPickerAsync()

CREATE
addContactAsync()

UPDATE
updateContactAsync()

DELETE
removeContactAsync()

PHONE
Contacts.Fields.PhoneNumbers

EMAIL
Contacts.Fields.Emails

ADDRESS
Contacts.Fields.Addresses

BIRTHDAY
Contacts.Fields.Birthday

COMPANY
Contacts.Fields.Company

JOB
Contacts.Fields.JobTitle

IMAGE
Contacts.Fields.Image

CONTACT ID
contact.id

CONTACT ARRAY
data

SDK 54
~15.0.11
```

------------------------------------------------------------------------

# 41. One-Line Memory Trick

Remember:

> **Permission → Read → Fields → Pick → CRUD**

``` text
Permission
    ↓
getContactsAsync()
    ↓
Fields
    ↓
presentContactPickerAsync()
    ↓
Create / Update / Delete
```

------------------------------------------------------------------------

# 42. Exam Trap

Don't confuse:

``` js
getContactsAsync()
```

with:

``` js
presentContactPickerAsync()
```

### `getContactsAsync()`

App contacts retrieve karti hai.

### `presentContactPickerAsync()`

Native picker open hota hai aur user contact select karta hai.

Also remember:

> **Android Expo Go mein contact writing operations par restrictions ho
> sakti hain; SDK 54 docs ke according development build may be required
> for operations such as adding contacts.**

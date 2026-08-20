# Expo SDK 54 --- Location (`expo-location`) --- Hinglish Notes

> **Exam Target:** Expo Go + Expo SDK 54\
> **Package:** `expo-location`\
> **SDK 54 recommended version:** `~19.0.8`

------------------------------------------------------------------------

## 1. `expo-location` kya hai?

`expo-location` Expo ka library hai jo app ko device ki geographic
location access karne deta hai.

Isse hum:

-   Current latitude/longitude le sakte hain
-   Current location ki accuracy jaan sakte hain
-   Last known location le sakte hain
-   Location changes ko watch kar sakte hain
-   Address ko coordinates mein convert kar sakte hain
-   Coordinates ko address mein convert kar sakte hain
-   Foreground/background location access handle kar sakte hain

------------------------------------------------------------------------

# 2. Installation

``` bash
npx expo install expo-location
```

SDK 54 ke liye approximately:

``` text
expo-location ~19.0.8
```

------------------------------------------------------------------------

# 3. Import

``` js
import * as Location from 'expo-location';
```

------------------------------------------------------------------------

# 4. Location ka Basic Flow

``` text
        Location
           ↓
 Request Permission
           ↓
    Permission OK?
      ↙        ↘
    YES         NO
     ↓           ↓
Get Location   Stop / Explain
     ↓
latitude + longitude
```

**Most important rule:**

> Location access karne se pehle appropriate permission request/check
> karo.

------------------------------------------------------------------------

# 5. Foreground vs Background Location

Ye **bahut important subjective + MCQ topic** hai.

## Foreground Location

App use karte waqt location access.

Example:

``` text
User app open karta hai
        ↓
App current location leti hai
```

Permission:

``` js
Location.requestForegroundPermissionsAsync()
```

------------------------------------------------------------------------

## Background Location

App background mein hone ke baad bhi location updates chahiye.

Example:

``` text
Fitness / Tracking App
        ↓
User app minimize karta hai
        ↓
Location tracking continue
```

Permission:

``` js
Location.requestBackgroundPermissionsAsync()
```

### Easy difference

  -------------------------------------------------------------------------------
  Foreground                              Background
  --------------------------------------- ---------------------------------------
  App active/use mein                     App background mein

  `requestForegroundPermissionsAsync()`   `requestBackgroundPermissionsAsync()`

  Simpler                                 More restricted

  Current location apps                   Tracking/navigation type apps
  -------------------------------------------------------------------------------

------------------------------------------------------------------------

# 6. Request Foreground Permission

Basic:

``` js
const { status } =
  await Location.requestForegroundPermissionsAsync();

if (status !== 'granted') {
  console.log('Permission denied');
  return;
}
```

Yahan:

``` js
status
```

permission ka current result deta hai.

------------------------------------------------------------------------

# 7. Get Current Location

Permission ke baad:

``` js
const location =
  await Location.getCurrentPositionAsync({});
```

Then:

``` js
console.log(location.coords.latitude);
console.log(location.coords.longitude);
```

Important API:

``` text
getCurrentPositionAsync()
```

------------------------------------------------------------------------

# 8. Complete Current Location Program

Ye **must-know exam code** hai:

``` js
import * as Location from 'expo-location';

import {
  View,
  Button,
  Text
} from 'react-native';

import { useState } from 'react';

export default function App() {

  const [location, setLocation] =
    useState(null);

  async function getLocation() {

    const { status } =
      await Location
        .requestForegroundPermissionsAsync();

    if (status !== 'granted') {
      alert('Permission denied');
      return;
    }

    const result =
      await Location
        .getCurrentPositionAsync({});

    setLocation(result);
  }

  return (
    <View>

      <Button
        title="Get Location"
        onPress={getLocation}
      />

      {location && (
        <Text>
          Latitude:
          {location.coords.latitude}

          {'\n'}

          Longitude:
          {location.coords.longitude}
        </Text>
      )}

    </View>
  );
}
```

------------------------------------------------------------------------

# 9. Code Samjho

Permission:

``` js
const { status } =
  await Location
    .requestForegroundPermissionsAsync();
```

User se foreground location permission maang rahe hain.

Check:

``` js
if (status !== 'granted') {
  return;
}
```

Permission nahi mili → location access mat karo.

Current location:

``` js
const result =
  await Location
    .getCurrentPositionAsync({});
```

Location object mil gaya.

Latitude:

``` js
result.coords.latitude
```

Longitude:

``` js
result.coords.longitude
```

------------------------------------------------------------------------

# 10. Latitude and Longitude

Location usually coordinates ke through represent hoti hai.

Example:

``` text
Latitude  = 23.0225
Longitude = 72.5714
```

### Latitude

North/South position batata hai.

Range:

``` text
-90 to +90
```

### Longitude

East/West position batata hai.

Range:

``` text
-180 to +180
```

### Easy trick

``` text
Latitude  → North / South
Longitude → East / West
```

------------------------------------------------------------------------

# 11. Location Object

`getCurrentPositionAsync()` se ek location object milta hai.

Conceptually:

``` js
{
  coords: {
    latitude: 23.0225,
    longitude: 72.5714,
    altitude: 50,
    accuracy: 10,
    heading: 0,
    speed: 0
  },

  timestamp: 123456789
}
```

Important:

``` text
location.coords.latitude
location.coords.longitude
location.coords.accuracy
location.coords.altitude
location.coords.heading
location.coords.speed
```

------------------------------------------------------------------------

# 12. `coords`

`coords` ke andar actual geographical information hoti hai.

### `latitude`

North/South position.

### `longitude`

East/West position.

### `accuracy`

Approximate accuracy in meters.

Example:

``` text
accuracy = 10
```

means location approximately 10 meters accuracy ke around ho sakti hai.

### `altitude`

Sea level ke relative altitude information.

### `heading`

Movement direction.

### `speed`

Movement speed.

------------------------------------------------------------------------

# 13. `getCurrentPositionAsync()`

Main API:

``` js
Location.getCurrentPositionAsync({})
```

Purpose:

> Current/new location fix obtain karna.

Example:

``` js
const location =
  await Location.getCurrentPositionAsync({});

console.log(
  location.coords.latitude
);
```

------------------------------------------------------------------------

# 14. `getLastKnownPositionAsync()`

Kabhi-kabhi hume fresh GPS fix ki zarurat nahi hoti.

Use:

``` js
const location =
  await Location.getLastKnownPositionAsync({});
```

Ye device ki **previously known location** return karne ki koshish karta
hai.

### Difference

``` text
getCurrentPositionAsync()
        ↓
Current/new location fix
```

``` text
getLastKnownPositionAsync()
        ↓
Previously known location
```

### Easy table

  API                             Meaning
  ------------------------------- ---------------------
  `getCurrentPositionAsync()`     Current location
  `getLastKnownPositionAsync()`   Last known location

**Exam line:**

> Last known location faster ho sakti hai, but necessarily current nahi
> hoti.

------------------------------------------------------------------------

# 15. Location Accuracy

You can pass options:

``` js
const location =
  await Location.getCurrentPositionAsync({
    accuracy: Location.Accuracy.High
  });
```

Common accuracy levels include:

``` text
Lowest
Low
Balanced
High
Highest
BestForNavigation
```

Example:

``` js
accuracy: Location.Accuracy.High
```

Meaning:

> Better accuracy ke liye request.

But higher accuracy generally more battery/resources use kar sakti hai.

------------------------------------------------------------------------

# 16. Simple Accuracy Example

``` js
const location =
  await Location.getCurrentPositionAsync({
    accuracy: Location.Accuracy.High
  });
```

Without specifying:

``` js
const location =
  await Location.getCurrentPositionAsync({});
```

------------------------------------------------------------------------

# 17. Geocoding

Geocoding means:

``` text
Address
   ↓
Latitude + Longitude
```

Example:

``` text
"Ahmedabad, India"
        ↓
coordinates
```

API:

``` js
Location.geocodeAsync()
```

Example:

``` js
const result =
  await Location.geocodeAsync(
    'Ahmedabad, India'
  );

console.log(result);
```

------------------------------------------------------------------------

# 18. Reverse Geocoding

Reverse geocoding is the opposite:

``` text
Latitude + Longitude
        ↓
Address
```

API:

``` js
Location.reverseGeocodeAsync()
```

Example:

``` js
const result =
  await Location.reverseGeocodeAsync({
    latitude: 23.0225,
    longitude: 72.5714
  });

console.log(result);
```

### Memorize

``` text
geocodeAsync()
        ↓
Address → Coordinates

reverseGeocodeAsync()
        ↓
Coordinates → Address
```

This is a **very common MCQ**.

------------------------------------------------------------------------

# 19. Geocoding Example

``` js
const result =
  await Location.geocodeAsync(
    'Ahmedabad, India'
  );

console.log(
  result[0].latitude
);

console.log(
  result[0].longitude
);
```

------------------------------------------------------------------------

# 20. Reverse Geocoding Example

``` js
const result =
  await Location.reverseGeocodeAsync({
    latitude: 23.0225,
    longitude: 72.5714
  });

console.log(result[0]);
```

Result may contain information such as:

``` text
city
country
district
street
postalCode
region
name
```

------------------------------------------------------------------------

# 21. Watch Location Changes

A tracking app may need location updates continuously.

Use:

``` js
Location.watchPositionAsync()
```

Basic idea:

``` js
const subscription =
  await Location.watchPositionAsync(
    {},
    location => {
      console.log(
        location.coords.latitude
      );
    }
  );
```

Whenever location changes, callback run hota hai.

------------------------------------------------------------------------

# 22. Stop Watching Location

`watchPositionAsync()` ek subscription return karta hai.

Stop:

``` js
subscription.remove();
```

Ye important hai.

Agar tracking ki zarurat nahi hai, listener/subscription remove karo.

------------------------------------------------------------------------

# 23. Watch Location Example

``` js
const subscription =
  await Location.watchPositionAsync(
    {
      accuracy: Location.Accuracy.High
    },

    location => {

      console.log(
        location.coords.latitude
      );

      console.log(
        location.coords.longitude
      );

    }
  );
```

Stop:

``` js
subscription.remove();
```

------------------------------------------------------------------------

# 24. `distanceInterval`

Location updates ko distance ke basis par control kar sakte hain.

Example:

``` js
const subscription =
  await Location.watchPositionAsync(
    {
      distanceInterval: 10
    },

    location => {
      console.log(location);
    }
  );
```

Meaning:

> Approximately every 10 meters of movement ke baad update
> request/trigger ho sakta hai.

Useful for:

-   Walking tracker
-   Running tracker
-   Delivery app
-   Navigation

------------------------------------------------------------------------

# 25. `timeInterval`

Updates ko time interval ke basis par configure kar sakte hain.

Example:

``` js
const subscription =
  await Location.watchPositionAsync(
    {
      timeInterval: 5000
    },

    location => {
      console.log(location);
    }
  );
```

Meaning:

``` text
5000 ms = 5 seconds
```

------------------------------------------------------------------------

# 26. `watchPositionAsync()` Mental Model

``` text
Start watching
      ↓
Location changes
      ↓
Callback runs
      ↓
New location
      ↓
Location changes
      ↓
Callback runs
      ↓
...
      ↓
subscription.remove()
      ↓
Stop watching
```

------------------------------------------------------------------------

# 27. Background Location

Foreground:

``` js
Location.requestForegroundPermissionsAsync()
```

Background:

``` js
Location.requestBackgroundPermissionsAsync()
```

Background location is more restricted because OS battery/privacy
policies apply.

------------------------------------------------------------------------

# 28. Background Location Task

Background location ke liye app ko background task setup karna padta
hai.

Typical architecture:

``` text
defineTask()
     ↓
requestBackgroundPermissionsAsync()
     ↓
startLocationUpdatesAsync()
     ↓
Location updates in background
```

Important APIs:

``` text
TaskManager
Location.startLocationUpdatesAsync()
Location.stopLocationUpdatesAsync()
```

------------------------------------------------------------------------

# 29. Why `expo-task-manager`?

Background tasks define/register karne ke liye Expo mein:

``` bash
npx expo install expo-task-manager
```

Import:

``` js
import * as TaskManager
  from 'expo-task-manager';
```

Task:

``` js
TaskManager.defineTask(
  'LOCATION_TASK',
  ({ data, error }) => {

    if (error) {
      console.log(error);
      return;
    }

    console.log(data);
  }
);
```

Then location updates:

``` js
await Location.startLocationUpdatesAsync(
  'LOCATION_TASK',
  {
    accuracy: Location.Accuracy.High
  }
);
```

Stop:

``` js
await Location.stopLocationUpdatesAsync(
  'LOCATION_TASK'
);
```

------------------------------------------------------------------------

# 30. Important Background Location Note

Background location is **not the same thing** as simply calling:

``` js
getCurrentPositionAsync()
```

`getCurrentPositionAsync()` gets a position when called.

Background tracking requires a background location task/update system.

------------------------------------------------------------------------

# 31. Check if Background Updates are Running

You can use:

``` js
const running =
  await Location.hasStartedLocationUpdatesAsync(
    'LOCATION_TASK'
  );

console.log(running);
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

# 32. Android Background Permission

Android background location has additional restrictions and permission
requirements.

Important concept:

``` text
Foreground permission
        ↓
Background permission
```

Do not assume that foreground permission automatically gives unlimited
background access.

------------------------------------------------------------------------

# 33. Location Services Enabled?

Permission milne ke baad bhi device ki location service disabled ho
sakti hai.

Check:

``` js
const enabled =
  await Location.hasServicesEnabledAsync();

console.log(enabled);
```

Result:

``` text
true / false
```

### Difference

``` text
Permission
```

means:

> App ko location access karne ki permission hai?

``` text
Services enabled
```

means:

> Device ki location service/GPS setting enabled hai?

These are **not the same thing**.

------------------------------------------------------------------------

# 34. Open Location Settings

If location services disabled hain, user ko settings open karne ke liye:

``` js
await Location.enableNetworkProviderAsync();
```

Android par network provider enable karne ka prompt use case ho sakta
hai.

For general exam understanding:

> Permission and device location services are separate concepts.

------------------------------------------------------------------------

# 35. Location Subscription Cleanup

React component mein watcher create kiya:

``` js
const subscription =
  await Location.watchPositionAsync(
    {},
    location => {
      console.log(location);
    }
  );
```

Kaam khatam:

``` js
subscription.remove();
```

Ye important hai because unnecessary watchers battery aur resources
consume kar sakte hain.

------------------------------------------------------------------------

# 36. Complete Simple Location App

``` js
import * as Location from 'expo-location';

import {
  View,
  Text,
  Button
} from 'react-native';

import { useState } from 'react';

export default function App() {

  const [location, setLocation] =
    useState(null);

  async function getLocation() {

    const { status } =
      await Location
        .requestForegroundPermissionsAsync();

    if (status !== 'granted') {
      alert('Location permission denied');
      return;
    }

    const result =
      await Location
        .getCurrentPositionAsync({
          accuracy:
            Location.Accuracy.High
        });

    setLocation(result);
  }

  return (
    <View>

      <Button
        title="Get My Location"
        onPress={getLocation}
      />

      {location && (
        <Text>

          Latitude:
          {location.coords.latitude}

          {'\n'}

          Longitude:
          {location.coords.longitude}

          {'\n'}

          Accuracy:
          {location.coords.accuracy}

        </Text>
      )}

    </View>
  );
}
```

------------------------------------------------------------------------

# 37. Location APIs --- Must Know

  API                                     Purpose
  --------------------------------------- ---------------------------------
  `requestForegroundPermissionsAsync()`   Foreground permission
  `requestBackgroundPermissionsAsync()`   Background permission
  `getCurrentPositionAsync()`             Current location
  `getLastKnownPositionAsync()`           Last known location
  `watchPositionAsync()`                  Watch location changes
  `geocodeAsync()`                        Address → coordinates
  `reverseGeocodeAsync()`                 Coordinates → address
  `hasServicesEnabledAsync()`             Location services status
  `startLocationUpdatesAsync()`           Background updates
  `stopLocationUpdatesAsync()`            Stop background updates
  `hasStartedLocationUpdatesAsync()`      Check background tracking
  `enableNetworkProviderAsync()`          Android network provider prompt

------------------------------------------------------------------------

# 38. Important Location Properties

``` text
location.coords.latitude
location.coords.longitude
location.coords.accuracy
location.coords.altitude
location.coords.heading
location.coords.speed
location.timestamp
```

------------------------------------------------------------------------

# 39. Most Important Differences

## Current vs Last Known

``` text
getCurrentPositionAsync()
→ Current/new location

getLastKnownPositionAsync()
→ Previously known location
```

------------------------------------------------------------------------

## Geocoding vs Reverse Geocoding

``` text
geocodeAsync()
→ Address → Coordinates
```

``` text
reverseGeocodeAsync()
→ Coordinates → Address
```

------------------------------------------------------------------------

## Foreground vs Background

``` text
Foreground
→ App active/use mein
```

``` text
Background
→ App background mein bhi updates
```

------------------------------------------------------------------------

## Permission vs Location Service

``` text
Permission
→ App ko access allowed hai?
```

``` text
Location service
→ Device ki location setting ON hai?
```

------------------------------------------------------------------------

# 40. Likely Subjective Questions

### Q1. What is `expo-location`?

**Answer:**

`expo-location` is an Expo library used to access the device's
geographical location. It provides APIs for getting current location,
watching location changes, geocoding, reverse geocoding and managing
foreground/background location permissions.

------------------------------------------------------------------------

### Q2. Explain how to get the current location.

Basic steps:

``` text
Request foreground permission
        ↓
Check status
        ↓
Call getCurrentPositionAsync()
        ↓
Read latitude/longitude
```

Code:

``` js
const { status } =
  await Location
    .requestForegroundPermissionsAsync();

if (status !== 'granted') {
  return;
}

const location =
  await Location
    .getCurrentPositionAsync({});

console.log(
  location.coords.latitude
);

console.log(
  location.coords.longitude
);
```

------------------------------------------------------------------------

### Q3. Difference between foreground and background location.

**Foreground:** App active/use mein hoti hai aur location access karti
hai.

**Background:** App background mein hone ke baad bhi location updates
receive kar sakti hai, subject to OS permissions/restrictions.

------------------------------------------------------------------------

### Q4. What is geocoding?

Geocoding converts an address into geographic coordinates.

``` js
Location.geocodeAsync(
  'Ahmedabad, India'
);
```

------------------------------------------------------------------------

### Q5. What is reverse geocoding?

Reverse geocoding converts coordinates into address information.

``` js
Location.reverseGeocodeAsync({
  latitude: 23.0225,
  longitude: 72.5714
});
```

------------------------------------------------------------------------

### Q6. What is `watchPositionAsync()`?

`watchPositionAsync()` continuously watches for location changes and
executes a callback when new location information is received.

------------------------------------------------------------------------

### Q7. How do you stop location watching?

``` js
subscription.remove();
```

------------------------------------------------------------------------

# 41. Objective / MCQ Gold

### 1. Location package?

`expo-location`

### 2. Current location?

`getCurrentPositionAsync()`

### 3. Last known location?

`getLastKnownPositionAsync()`

### 4. Foreground permission?

`requestForegroundPermissionsAsync()`

### 5. Background permission?

`requestBackgroundPermissionsAsync()`

### 6. Watch location?

`watchPositionAsync()`

### 7. Stop watcher?

`subscription.remove()`

### 8. Address → coordinates?

`geocodeAsync()`

### 9. Coordinates → address?

`reverseGeocodeAsync()`

### 10. Latitude property?

``` text
location.coords.latitude
```

### 11. Longitude property?

``` text
location.coords.longitude
```

### 12. Check location services?

``` text
hasServicesEnabledAsync()
```

### 13. Start background updates?

``` text
startLocationUpdatesAsync()
```

### 14. Stop background updates?

``` text
stopLocationUpdatesAsync()
```

### 15. Location accuracy property?

``` text
location.coords.accuracy
```

### 16. Latitude range?

``` text
-90 to +90
```

### 17. Longitude range?

``` text
-180 to +180
```

### 18. Background task package?

``` text
expo-task-manager
```

### 19. SDK 54 `expo-location` version?

``` text
~19.0.8
```

------------------------------------------------------------------------

# 42. Five Must-Know Codes

## 1. Permission

``` js
const { status } =
  await Location
    .requestForegroundPermissionsAsync();

if (status !== 'granted') {
  return;
}
```

## 2. Current Location

``` js
const location =
  await Location
    .getCurrentPositionAsync({});

console.log(
  location.coords.latitude
);

console.log(
  location.coords.longitude
);
```

## 3. Last Known Location

``` js
const location =
  await Location
    .getLastKnownPositionAsync({});
```

## 4. Watch Location

``` js
const subscription =
  await Location.watchPositionAsync(
    {},
    location => {
      console.log(
        location.coords.latitude
      );
    }
  );
```

Stop:

``` js
subscription.remove();
```

## 5. Reverse Geocoding

``` js
const result =
  await Location.reverseGeocodeAsync({
    latitude: 23.0225,
    longitude: 72.5714
  });

console.log(result);
```

------------------------------------------------------------------------

# 43. Last-Minute Location Cheat Sheet

``` text
PACKAGE
expo-location

INSTALL
npx expo install expo-location

CURRENT LOCATION
getCurrentPositionAsync()

LAST LOCATION
getLastKnownPositionAsync()

FOREGROUND
requestForegroundPermissionsAsync()

BACKGROUND
requestBackgroundPermissionsAsync()

WATCH
watchPositionAsync()

STOP WATCH
subscription.remove()

ADDRESS → COORDINATES
geocodeAsync()

COORDINATES → ADDRESS
reverseGeocodeAsync()

LATITUDE
coords.latitude

LONGITUDE
coords.longitude

ACCURACY
coords.accuracy

LOCATION SERVICE
hasServicesEnabledAsync()

BACKGROUND START
startLocationUpdatesAsync()

BACKGROUND STOP
stopLocationUpdatesAsync()

SDK 54
~19.0.8
```

------------------------------------------------------------------------

# 44. One-Line Memory Trick

Remember:

> **Permission → Current Location → Coordinates → Watch → Geocode**

``` text
Permission
    ↓
getCurrentPositionAsync()
    ↓
latitude / longitude
    ↓
watchPositionAsync()
    ↓
geocode / reverseGeocode
```

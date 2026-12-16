# Location (`expo-location` — Expo SDK 58)

> **Version:** Expo SDK 58 (`expo-location` v58)  
> **Compatibility:** React Native 0.88+ | iOS & Android

---

## Table of Contents

1. [Chapter 1 - Introduction to `expo-location`](#chapter-1---introduction-to-expo-location)
2. [Chapter 2 - Installation & Setup (SDK 58)](#chapter-2---installation--setup-sdk-58)
3. [Chapter 3 - Request Foreground Location Permission](#chapter-3---request-foreground-location-permission)
4. [Chapter 4 - Get Current Location](#chapter-4---get-current-location)
5. [Chapter 5 - Last Known Location](#chapter-5---last-known-location)
6. [Chapter 6 - Live Location Tracking (`watchPositionAsync()`)](#chapter-6---live-location-tracking-watchpositionasync)
7. [Chapter 7 - Location Accuracy (`Location.Accuracy`)](#chapter-7---location-accuracy-locationaccuracy)
8. [Chapter 8 - Reverse Geocoding (`reverseGeocodeAsync()`)](#chapter-8---reverse-geocoding-reversegeocodeasync)
9. [Chapter 9 - Geocoding (`geocodeAsync()`)](#chapter-9---geocoding-geocodeasync)
10. [Chapter 10 - Device Heading (Compass)](#chapter-10---device-heading-compass)
11. [Chapter 11 - Check Location Services (GPS)](#chapter-11---check-location-services-gps)
12. [Chapter 12 - Understanding the Complete Location Object](#chapter-12---understanding-the-complete-location-object)
13. [What's New in `expo-location` v58 (SDK 58)](#whats-new-in-expo-location-v58-sdk-58)

---

# Chapter 1 - Introduction to `expo-location`

## What is `expo-location`?

`expo-location` is an Expo SDK module that allows your React Native application to access the device's location using GPS, Wi-Fi, and mobile networks.

With this package, you can:

- Get the user's current location
- Track the user's location in real time
- Get the last known location
- Convert latitude and longitude into a readable address
- Convert an address into latitude and longitude
- Check whether location services are enabled
- Get the device's heading (compass direction)
- Request location permissions from the user

`expo-location` is commonly used in applications like:

- Food Delivery Apps
- Ride Booking Apps
- Maps & Navigation Apps
- Fitness Tracking Apps
- Weather Apps
- Nearby Places Finder
- Attendance Apps
- Travel Applications

---

## Why Do We Need Location?

Many modern mobile applications depend on the user's location to provide better services.

### Food Delivery
- Show nearby restaurants
- Track delivery partner
- Detect delivery address

### Ride Booking
- Detect pickup location
- Track driver in real time
- Calculate travel distance

### Weather App
- Detect current city
- Show local weather

### Fitness App
- Track running route
- Calculate total distance
- Measure speed

### Navigation App
- Show current position
- Find shortest path
- Provide turn-by-turn directions

---

## How Does Expo Get Your Location?

Your device can determine its location using multiple sources.

### 1. GPS (Global Positioning System)
GPS uses satellites to calculate your exact position.

- **Advantages:** Very accurate, works outdoors, best for navigation.
- **Disadvantages:** Uses more battery, can be slower indoors.

### 2. Wi-Fi
Nearby Wi-Fi networks can help estimate your location.

- **Advantages:** Fast, works indoors.
- **Disadvantages:** Less accurate than GPS.

### 3. Mobile Network (Cell Towers)
The device estimates location using nearby cellular towers.

- **Advantages:** Available almost everywhere, low battery usage.
- **Disadvantages:** Less accurate.

Expo automatically chooses the best available source depending on your requested accuracy.

---

## What is GPS?

GPS (Global Positioning System) is a satellite-based navigation system. Multiple satellites orbit the Earth, and your phone communicates with them to determine its exact location.

The location is represented using **Latitude** and **Longitude**:

```text
Latitude : 28.6139
Longitude: 77.2090
```

*(This location represents New Delhi.)*

---

## What is Latitude?

Latitude tells how far a location is north or south of the Equator.

- **Range:** `-90°` to `+90°`
- **Positive latitude:** North of the Equator
- **Negative latitude:** South of the Equator

Examples:
```text
New Delhi Latitude: 28.6139
Mumbai    Latitude: 19.0760
```

---

## What is Longitude?

Longitude tells how far a location is east or west of the Prime Meridian.

- **Range:** `-180°` to `+180°`
- **Positive longitude:** East of the Prime Meridian
- **Negative longitude:** West of the Prime Meridian

Examples:
```text
New Delhi Longitude: 77.2090
Mumbai    Longitude: 72.8777
```

Together, **Latitude** and **Longitude** uniquely identify a location. Without both values, the location cannot be accurately identified.

---

## What is Accuracy?

Accuracy tells how close the reported location is to the user's actual position.

```text
Accuracy: 5 meters
```

This means the user is somewhere within approximately 5 meters of the reported coordinates.

**Lower accuracy value = More precise location.**

- `Accuracy = 3 meters` → Very accurate
- `Accuracy = 100 meters` → Less accurate

---

## Foreground vs. Background Location

### Foreground Location
Your application accesses the user's location **only while the app is open and actively being used**.
- **Examples:** Maps App, Food Delivery App, Ride Booking App.
- This is the most common type of location permission.

### Background Location
Your application can continue receiving location updates **even after the user minimizes or closes the app**.
- **Examples:** Fitness Tracker, Running App, Delivery Partner Tracking, Fleet Tracking.
- Requires additional permissions and should only be used when necessary.

---

## What Can We Build Using Expo Location?

By the end of this module, you'll be able to build:

- Current Location App
- Live GPS Tracker
- Address Finder
- Nearby Places App
- Weather App Based on Location
- Ride Booking Features
- Delivery Tracking
- Running Tracker
- Compass App
- Distance Calculator

---

# Chapter 2 - Installation & Setup (SDK 58)

Before we can access the device's location, we need to install the **`expo-location`** package and configure the required permissions.

## Step 1 - Install Expo Location

Install the official Expo Location package compatible with Expo SDK 58:

```bash
npx expo install expo-location
```

**Why use `npx expo install` instead of `npm install`?**  
Because Expo automatically installs the exact version (`~58.0.x`) that is compatible with your current Expo SDK 58 project, avoiding version mismatch issues.

---

## Step 2 - Configure `app.json` (Config Plugin)

For development builds and production apps (iOS & Android), add the `expo-location` config plugin to your `app.json` (or `app.config.js`):

```json
{
  "expo": {
    "plugins": [
      [
        "expo-location",
        {
          "locationAlwaysAndWhenInUsePermission": "Allow $(PRODUCT_NAME) to use your location."
        }
      ]
    ]
  }
}
```

> **Note:** After updating `app.json`, rebuild your native project (`npx expo prebuild` or `eas build`) for the permission strings to take effect.

---

## Step 3 - Import the Package

Import `Location` inside your component:

```js
import * as Location from "expo-location";
```

**Why `* as Location`?**  
Because the package exports many functions (`requestForegroundPermissionsAsync`, `getCurrentPositionAsync`, `watchPositionAsync`, `reverseGeocodeAsync`, `geocodeAsync`, `getHeadingAsync`, etc.). Importing everything under the `Location` namespace keeps your code clean and organized.

---

## Understanding Location Permissions

For privacy reasons, Android and iOS never allow an app to access location directly. The app must first ask the user for permission.

```text
Allow "My App" to access your location?
[ Allow While Using App ]
[ Don't Allow ]
```

### Types of Location Permissions

1. **Foreground Permission** (`Location.requestForegroundPermissionsAsync()`): Access location only while the app is open (Google Maps, Uber, Swiggy, Zomato).
2. **Background Permission** (`Location.requestBackgroundPermissionsAsync()`): Continue receiving updates in the background (Fitness Apps, Delivery Partner Apps, Live GPS Tracking).

### Permission Flow

```text
App Starts
    ↓
Ask Permission
    ↓
User Response
    ├── Allowed ──> Get Location
    └── Denied  ──> Show Error Message
```

### Understanding Permission Status (SDK 58)

```js
const permission = await Location.requestForegroundPermissionsAsync();
console.log(permission);
```

Possible output:

```js
{
  status: "granted",
  granted: true,
  canAskAgain: true,
  expires: "never",
  ios: {
    scope: "whenInUse",
    accuracy: "full"
  }
}
```

> **SDK 58 Breaking Change (iOS):** In `expo-location` v58, the stale top-level `scope` and `accuracy` properties were removed from the permission response. Always read them from `permission.ios?.scope` and `permission.ios?.accuracy`.

### Important Properties

- **`status`**: `"granted"` | `"denied"` | `"undetermined"`
- **`granted`**: Boolean (`true` if permission is granted, `false` otherwise)
- **`canAskAgain`**: Boolean (`false` if the user selected "Don't ask again" — in this case, guide them to device Settings)
- **`expires`**: Usually `"never"`

> **Important Note:** Installing the package does **not** automatically grant location access. No permission = No location access.

---

# Chapter 3 - Request Foreground Location Permission

Before accessing the user's location, we must first request foreground permission.

## Function & Syntax

```js
const permission = await Location.requestForegroundPermissionsAsync();
```

Since this function waits for user interaction, it returns a **Promise**, so we use `await`.

## Example 1 - Request Permission

```jsx
import { Button, View } from "react-native";
import * as Location from "expo-location";

export default function App() {
  const requestPermission = async () => {
    const permission = await Location.requestForegroundPermissionsAsync();
    console.log(permission);
  };

  return (
    <View style={{ flex: 1, justifyContent: "center", alignItems: "center" }}>
      <Button title="Request Permission" onPress={requestPermission} />
    </View>
  );
}
```

## Example 2 - Complete Example with Alert & Error Handling

```jsx
import { View, Button, Alert } from "react-native";
import * as Location from "expo-location";

export default function App() {
  const requestPermission = async () => {
    try {
      const permission = await Location.requestForegroundPermissionsAsync();

      if (permission.granted) {
        Alert.alert("Success", "Location Permission Granted");
      } else {
        Alert.alert(
          "Permission Denied",
          "Location permission is required to continue."
        );
      }
    } catch (error) {
      console.log(error);
    }
  };

  return (
    <View style={{ flex: 1, justifyContent: "center", alignItems: "center" }}>
      <Button
        title="Request Location Permission"
        onPress={requestPermission}
      />
    </View>
  );
}
```

---

# Chapter 4 - Get Current Location

Now that we have permission, we can fetch the device's live location at this moment using:

```js
const location = await Location.getCurrentPositionAsync();
```

## Basic Flow

```text
User Opens App → Request Permission → Permission Granted → Call getCurrentPositionAsync() → Location Object Returned
```

## Display Current Location on Screen

```jsx
import { useState } from "react";
import { View, Button, Text } from "react-native";
import * as Location from "expo-location";

export default function App() {
  const [location, setLocation] = useState(null);

  const getLocation = async () => {
    try {
      const permission = await Location.requestForegroundPermissionsAsync();
      if (!permission.granted) return;

      const currentLocation = await Location.getCurrentPositionAsync({
        accuracy: Location.Accuracy.High,
      });

      setLocation(currentLocation);
    } catch (error) {
      console.log(error);
    }
  };

  return (
    <View
      style={{
        flex: 1,
        justifyContent: "center",
        alignItems: "center",
        gap: 10,
      }}
    >
      <Button title="Get Current Location" onPress={getLocation} />

      {location && (
        <>
          <Text>Latitude: {location.coords.latitude}</Text>
          <Text>Longitude: {location.coords.longitude}</Text>
          <Text>Accuracy: {location.coords.accuracy} m</Text>
          <Text>Altitude: {location.coords.altitude}</Text>
          <Text>Speed: {location.coords.speed}</Text>
          <Text>Heading: {location.coords.heading}</Text>
        </>
      )}
    </View>
  );
}
```

---

# Chapter 5 - Last Known Location

`Location.getLastKnownPositionAsync()` returns the **most recently cached location** stored by the device without immediately turning on GPS.

## Why Use Last Known Location?

- **Faster Response:** Instant result without waiting for a GPS lock.
- **Saves Battery:** Avoids waking up the GPS hardware unnecessarily.
- **Better UX:** Show a cached location immediately, then refresh with `getCurrentPositionAsync()`.

> **Important:** It can return `null` if the device has no cached location (e.g., GPS has never been used or device was recently reset). Always check for `null`.

## Safe Example (Fallback to Current Location)

```jsx
import { useState } from "react";
import { View, Button, Text } from "react-native";
import * as Location from "expo-location";

export default function App() {
  const [location, setLocation] = useState(null);

  const getLastLocation = async () => {
    try {
      const permission = await Location.requestForegroundPermissionsAsync();
      if (!permission.granted) return;

      let lastLocation = await Location.getLastKnownPositionAsync();

      if (!lastLocation) {
        lastLocation = await Location.getCurrentPositionAsync({
          accuracy: Location.Accuracy.High,
        });
      }

      setLocation(lastLocation);
    } catch (error) {
      console.log(error);
    }
  };

  return (
    <View
      style={{
        flex: 1,
        justifyContent: "center",
        alignItems: "center",
        gap: 10,
      }}
    >
      <Button title="Get Last Known Location" onPress={getLastLocation} />

      {location ? (
        <>
          <Text>Latitude: {location.coords.latitude}</Text>
          <Text>Longitude: {location.coords.longitude}</Text>
          <Text>Accuracy: {location.coords.accuracy} m</Text>
        </>
      ) : (
        <Text>No Cached Location Available</Text>
      )}
    </View>
  );
}
```

## Current Location vs. Last Known Location

| Current Location | Last Known Location |
| :--- | :--- |
| Uses GPS | Uses Cached Location |
| More Accurate | May Be Old |
| Takes More Time | Very Fast |
| Uses More Battery | Saves Battery |
| Live Location | Previously Saved Location |

---

# Chapter 6 - Live Location Tracking (`watchPositionAsync()`)

To continuously track the user's location while they move, use:

```js
const subscription = await Location.watchPositionAsync(options, callback);
```

## Common Options

- **`accuracy`**: Controls GPS accuracy (e.g., `Location.Accuracy.High`).
- **`distanceInterval`**: Minimum distance (in meters) before sending another update.
- **`timeInterval`**: Minimum time (in milliseconds) between updates *(mainly supported on Android; iOS manages update timing automatically)*.

## Stopping Live Tracking

Always call `subscription.remove()` when tracking is no longer needed (or when the component unmounts) to prevent battery drain and memory leaks.

## Complete Example (Start & Stop Tracking)

```jsx
import { useRef, useState } from "react";
import { View, Button, Text } from "react-native";
import * as Location from "expo-location";

export default function App() {
  const [location, setLocation] = useState(null);
  const subscriptionRef = useRef(null);

  const startTracking = async () => {
    const permission = await Location.requestForegroundPermissionsAsync();
    if (!permission.granted) return;

    subscriptionRef.current = await Location.watchPositionAsync(
      {
        accuracy: Location.Accuracy.High,
        distanceInterval: 5,
      },
      (newLocation) => {
        setLocation(newLocation);
      }
    );
  };

  const stopTracking = () => {
    if (subscriptionRef.current) {
      subscriptionRef.current.remove();
      subscriptionRef.current = null;
      console.log("Tracking Stopped");
    }
  };

  return (
    <View
      style={{
        flex: 1,
        justifyContent: "center",
        alignItems: "center",
        gap: 10,
      }}
    >
      <Button title="Start Tracking" onPress={startTracking} />
      <Button title="Stop Tracking" onPress={stopTracking} />

      {location && (
        <>
          <Text>Latitude: {location.coords.latitude}</Text>
          <Text>Longitude: {location.coords.longitude}</Text>
          <Text>Speed: {location.coords.speed}</Text>
        </>
      )}
    </View>
  );
}
```

---

# Chapter 7 - Location Accuracy (`Location.Accuracy`)

Expo provides 6 accuracy levels to balance **precision**, **battery consumption**, and **speed**:

| Accuracy Level | Primary Source | Battery Usage | Best For |
| :--- | :--- | :--- | :--- |
| `Location.Accuracy.Lowest` | Cell Towers | Lowest | News, Weather, City Detection |
| `Location.Accuracy.Low` | Wi-Fi / Cell | Low | Store Finder, Restaurant Finder |
| `Location.Accuracy.Balanced` | GPS + Wi-Fi + Cell | Medium | Most Apps, Delivery, Attendance *(Recommended Default)* |
| `Location.Accuracy.High` | GPS | High | Ride Booking, Live Tracking |
| `Location.Accuracy.Highest` | GPS (High Precision) | Very High | Running Trackers, Field Surveys |
| `Location.Accuracy.BestForNavigation` | Continuous GPS + Sensors | Maximum | Turn-by-Turn Navigation (Google Maps, Uber) |

> **Best Practice:** Always choose the **lowest accuracy** that satisfies your app's requirements to preserve battery life.

---

# Chapter 8 - Reverse Geocoding (`reverseGeocodeAsync()`)

**Reverse Geocoding** converts **Latitude & Longitude** into a **human-readable address**.

```text
Coordinates (28.6139, 77.2090) ──> India Gate, Rajpath, New Delhi, Delhi, India, 110001
```

## Example

```jsx
import { useState } from "react";
import { View, Button, Text } from "react-native";
import * as Location from "expo-location";

export default function App() {
  const [address, setAddress] = useState(null);

  const getAddress = async () => {
    const permission = await Location.requestForegroundPermissionsAsync();
    if (!permission.granted) return;

    const location = await Location.getCurrentPositionAsync();
    const result = await Location.reverseGeocodeAsync({
      latitude: location.coords.latitude,
      longitude: location.coords.longitude,
    });

    if (result.length > 0) {
      setAddress(result[0]);
    }
  };

  return (
    <View
      style={{
        flex: 1,
        justifyContent: "center",
        alignItems: "center",
        gap: 10,
      }}
    >
      <Button title="Get Address" onPress={getAddress} />

      {address && (
        <>
          <Text>Name: {address.name}</Text>
          <Text>Street: {address.street}</Text>
          <Text>City: {address.city}</Text>
          <Text>District: {address.district}</Text>
          <Text>State: {address.region}</Text>
          <Text>Country: {address.country}</Text>
          <Text>Postal Code: {address.postalCode}</Text>
        </>
      )}
    </View>
  );
}
```

---

# Chapter 9 - Geocoding (`geocodeAsync()`)

**Geocoding** converts a **human-readable address** into **Latitude & Longitude**.

```text
"New Delhi" ──> Latitude: 28.6139, Longitude: 77.2090
```

## Dynamic Address Search Example

```jsx
import { useState } from "react";
import { View, TextInput, Button, Text } from "react-native";
import * as Location from "expo-location";

export default function App() {
  const [address, setAddress] = useState("");
  const [location, setLocation] = useState(null);

  const searchLocation = async () => {
    if (!address.trim()) return;

    const result = await Location.geocodeAsync(address);
    if (result.length > 0) {
      setLocation(result[0]);
    }
  };

  return (
    <View
      style={{
        flex: 1,
        justifyContent: "center",
        alignItems: "center",
        padding: 20,
        gap: 10,
      }}
    >
      <TextInput
        placeholder="Enter Address"
        value={address}
        onChangeText={setAddress}
        style={{ borderWidth: 1, width: "100%", padding: 10 }}
      />
      <Button title="Search" onPress={searchLocation} />

      {location && (
        <>
          <Text>Latitude: {location.latitude}</Text>
          <Text>Longitude: {location.longitude}</Text>
        </>
      )}
    </View>
  );
}
```

## Geocoding vs. Reverse Geocoding

| Geocoding | Reverse Geocoding |
| :--- | :--- |
| Address → Coordinates | Coordinates → Address |
| Input: String | Input: `{ latitude, longitude }` |
| Output: Coordinates Array | Output: Address Array |
| Used for Search | Used for Display |

---

# Chapter 10 - Device Heading (Compass)

Heading tells you **which direction the device is facing** in degrees (`0°` = North, `90°` = East, `180°` = South, `270°` = West).

## Example with Direction Helper

```jsx
import { useState } from "react";
import { View, Button, Text } from "react-native";
import * as Location from "expo-location";

const getDirection = (degree) => {
  if (degree >= 337.5 || degree < 22.5) return "North";
  if (degree >= 22.5 && degree < 67.5) return "North-East";
  if (degree >= 67.5 && degree < 112.5) return "East";
  if (degree >= 112.5 && degree < 157.5) return "South-East";
  if (degree >= 157.5 && degree < 202.5) return "South";
  if (degree >= 202.5 && degree < 247.5) return "South-West";
  if (degree >= 247.5 && degree < 292.5) return "West";
  return "North-West";
};

export default function App() {
  const [heading, setHeading] = useState(null);

  const getHeading = async () => {
    const result = await Location.getHeadingAsync();
    setHeading(result);
  };

  return (
    <View
      style={{
        flex: 1,
        justifyContent: "center",
        alignItems: "center",
        gap: 10,
      }}
    >
      <Button title="Get Heading" onPress={getHeading} />

      {heading && (
        <>
          <Text>True Heading: {heading.trueHeading}°</Text>
          <Text>Magnetic Heading: {heading.magHeading}°</Text>
          <Text>Direction: {getDirection(heading.trueHeading)}</Text>
          <Text>Accuracy: {heading.accuracy}</Text>
        </>
      )}
    </View>
  );
}
```

> **Note:** Always test heading on a **real physical device** with a magnetometer sensor. Emulators/simulators typically do not provide real compass data.

---

# Chapter 11 - Check Location Services (GPS)

Even if location **permission** is granted, the app cannot fetch location if the device's **Location Services (GPS)** are turned OFF.

## Production-Ready Flow

```jsx
import { Alert } from "react-native";
import * as Location from "expo-location";

const getLocation = async () => {
  const permission = await Location.requestForegroundPermissionsAsync();
  if (!permission.granted) {
    Alert.alert("Permission Required", "Location permission is required.");
    return;
  }

  const gpsEnabled = await Location.hasServicesEnabledAsync();
  if (!gpsEnabled) {
    Alert.alert("GPS Disabled", "Please enable Location Services.");
    return;
  }

  const location = await Location.getCurrentPositionAsync();
  console.log(location);
};
```

### Android High Accuracy Mode

On **Android only**, you can prompt the user to enable High Accuracy Location Mode:

```js
await Location.enableNetworkProviderAsync();
```

---

# Chapter 12 - Understanding the Complete Location Object

Every location function returns an object with the following structure:

```js
{
  coords: {
    latitude: 28.6139,          // North/South position (-90 to +90)
    longitude: 77.2090,         // East/West position (-180 to +180)
    altitude: 215.3,            // Height above sea level in meters
    accuracy: 5,                // Horizontal accuracy radius in meters
    altitudeAccuracy: 4,        // Vertical accuracy in meters (may be null)
    heading: 90,                // Direction of movement in degrees (0°–360°)
    speed: 1.8                  // Speed in meters per second (m/s)
  },
  timestamp: 1754037892000      // Unix timestamp in milliseconds
}
```

## Destructuring Example

```js
const {
  coords: {
    latitude,
    longitude,
    accuracy,
    altitude,
    altitudeAccuracy,
    heading,
    speed,
  },
  timestamp,
} = location;

const readableDate = new Date(timestamp).toLocaleString();
```

> **Tip:** Properties like `altitude`, `altitudeAccuracy`, `speed`, and `heading` may return `null` depending on device hardware, GPS signal, or whether the user is stationary. Always check for `null` before using them.

---

# What's New in `expo-location` v58 (SDK 58)

- **iOS Permission Response Cleanup (Breaking Change):** Top-level `scope` and `accuracy` properties were removed from `getForegroundPermissionsAsync()` and `requestForegroundPermissionsAsync()`. Access them via `permission.ios?.scope` and `permission.ios?.accuracy`.
- **Background Permission Consistency (iOS):** `getBackgroundPermissionsAsync()` and `requestBackgroundPermissionsAsync()` now include `scope` and `accuracy` under `ios`.
- **Android Background Updates Fix:** Fixed `timeInterval` and `distanceInterval` being ignored during background location updates, and fixed `startLocationUpdatesAsync` requiring `FOREGROUND_SERVICE_LOCATION` on Android 14+ when no `foregroundService` option is passed.
- **Opt-in Next-Gen API (`expo-location/next`):** Expo SDK 58 introduces an experimental preview of the next-generation `expo-location` API under `expo-location/next` alongside the stable API covered in these notes.
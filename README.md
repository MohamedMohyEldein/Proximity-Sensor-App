# 🔴 Proximity Indicator App

An Android application that uses the device's **proximity sensor** to visually indicate whether an object is near or far from the phone screen — displayed as a color-changing circle.

---

## 📱 Features

- Displays a **green circle** when no object is detected nearby
- Switches to a **red circle** when an object is detected close to the screen
- Reverts back to **green** when the object moves away
- Properly preserves circle shape when changing colors using `GradientDrawable`
- Registers and unregisters the sensor in `onResume` / `onPause` to save battery

---

## 🔵 Demo

| State | Circle Color | Meaning |
|---|---|---|
| No object nearby | 🟢 Green | Sensor reads `maxRange` |
| Object detected | 🔴 Red | Sensor reads `0.0` |

---

## ⚙️ How It Works

### Proximity Sensor
The app uses `Sensor.TYPE_PROXIMITY` to detect nearby objects:

```kotlin
proximitySensor = sensorManager.getDefaultSensor(Sensor.TYPE_PROXIMITY)
```

The sensor returns a value in cm. Most devices are **binary** — they return either:
- `0.0` → object is **near**
- `maxRange` (typically `5.0 cm`) → object is **far**

### Detection Logic
Instead of hardcoding a threshold, the app uses the sensor's own `maximumRange` for reliable cross-device behavior:

```kotlin
val maxRange = proximitySensor?.maximumRange ?: 0f

if (event.values[0] < maxRange) {
    drawable.setColor(Color.RED)   // near
} else {
    drawable.setColor(Color.GREEN) // far
}
```

### Color Change
The circle is a `View` backed by an oval `GradientDrawable`. Color is changed through the drawable — **not** `setBackgroundColor()` — to preserve the circular shape:

```kotlin
val drawable = viewCircle.background as GradientDrawable
drawable.setColor(Color.RED)
```

> ⚠️ Using `setBackgroundColor()` replaces the drawable entirely, turning the circle into a rectangle.

### Sensor Lifecycle
The sensor is registered and unregistered with the activity lifecycle to avoid battery drain:

```kotlin
override fun onResume() {
    super.onResume()
    proximitySensor?.also { proximity ->
        sensorManager.registerListener(this, proximity, SensorManager.SENSOR_DELAY_NORMAL)
    }
}

override fun onPause() {
    super.onPause()
    sensorManager.unregisterListener(this)
}
```

---

## 🗂️ Project Structure

```
proximityapp/
├── MainActivity.kt              # Sensor logic + color change
└── res/
    ├── drawable/
    │   └── circle.xml           # Oval shape drawable (green default)
    └── layout/
        └── activity_main.xml    # CoordinatorLayout with centered View
```

### `circle.xml`
```xml
<?xml version="1.0" encoding="utf-8"?>
<shape xmlns:android="http://schemas.android.com/apk/res/android"
    android:shape="oval">
    <solid android:color="#00FF00" />
</shape>
```

### `activity_main.xml`
```xml
<View
    android:id="@+id/circleView"
    android:layout_width="200dp"
    android:layout_height="200dp"
    android:layout_gravity="center"
    android:background="@drawable/circle" />
```

> ⚠️ Width and height must be **equal** for a perfect circle. Unequal values produce an oval.

---

## 🧱 Key Classes Used

| Class | Purpose |
|---|---|
| `SensorManager` | System service to access device sensors |
| `Sensor` | Represents the proximity sensor hardware |
| `SensorEventListener` | Callback interface for sensor readings |
| `SensorEvent` | Holds the proximity reading (`values[0]`) |
| `GradientDrawable` | Allows color change while preserving oval shape |

---

## 📌 Hardware Limitation

> The proximity sensor **cannot** measure an exact distance of 20 cm.

The sensor chip outputs only two discrete values (near / far). This is a **hardware constraint** — no Android API, Flutter package, or third-party library can change this behavior. The detection range is physically fixed at ~5 cm on most devices.

For precise distance measurement, alternatives include:
- **Camera-based** estimation using object size in frame
- **ARCore** real-world depth measurement
- **External ultrasonic sensor** (e.g. HC-SR04) via Bluetooth

---

## 🚀 Getting Started

1. Clone the repo
2. Open in **Android Studio**
3. Run on a **physical device** (emulators may not simulate the proximity sensor)
4. Cover the top of the phone with your hand and watch the circle turn red

---

## ⚙️ Tech Stack

- **Language:** Kotlin
- **Min SDK:** 21 (Android 5.0)
- **Architecture:** Single Activity
- **UI:** XML layout with `GradientDrawable` for dynamic color

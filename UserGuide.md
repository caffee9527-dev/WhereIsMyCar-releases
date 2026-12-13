# User guide

**[中文](使用說明.md) · English** ｜ [Home 回首頁](README.md)

- Created: 2026-12-09 11:52:33 +08:00
- Last updated: 2026-12-13 10:07:17 +08:00
- Status: current
- Applies to: base commit 6bb5c5a (with the auto-find switch, the adjustable same-spot distance, and saving records as waypoints)

Language: Settings → General → Language lets you choose System, 繁體中文 or English. All screens switch right away.

## Which method suits your vehicle

| Vehicle | Best method |
|---|---|
| Bicycle, scooter | **NFC sticker**: stick it near the handlebar or dashboard and tap it with your phone when you park. The simplest option. |
| Car | **Car Bluetooth**: the spot is saved the moment you switch off and Bluetooth disconnects, hands-free. |
| Car, scooter with under-seat storage | **Bluetooth beacon**: leave a small device that sends a Bluetooth Low Energy signal in the car or storage box, and the spot is saved when you walk away. |
| Any vehicle | **Save it yourself**: no sticker or beacon needed. Press "P" on the main screen, or long-press the app icon and choose "Park now". Handy for rentals or a friend's car too. |

**Reuse old gadgets as a beacon:** no need to buy anything. A retired fitness band or a Bluetooth sensor such as a Xiaomi thermometer works fine left in the vehicle.

Use one automatic method or combine them; saving it yourself always works.

## 1. First start
1. Open the app and allow **Location (precise)**, **Notifications** and **Nearby devices**.
2. Open **Settings** and turn on one or more of the ways to save your parking spot. They work independently, and you can turn on all of them.
3. If several of them fire for the same parking, only one record is kept within 3 minutes.

## 2. Save your spot by hand
- **"P" button** at the bottom left of the main screen: confirm, and your current location is saved as the parking spot.
- **Long-press the app icon → "Park now"**: saves the spot in the background without opening the app. You can drag this shortcut to your home screen.

## 3. NFC sticker (NTAG)
- Any NTAG213/215/216 sticker works. Use an "on-metal" sticker if it goes on metal.
- Stick it where your phone easily reaches it when you get out: the centre console, the door panel, next to the cup holder; on a scooter, near the dashboard.
- **Settings → NTAG**: "Set up NTAG" writes and registers a new sticker, "Update NTAG" rewrites one, "Remove NTAG" erases it ("Erase") or just unlinks it ("Unlink") if the sticker is lost.
- **How to use**: after parking, with the screen on and unlocked, tap the back of the phone on the sticker. A short vibration means it is saving; two short vibrations mean the location was found.

## 4. Car Bluetooth
1. Pair your phone with the car (or helmet headset) in the phone's Bluetooth settings.
2. **Settings → Bluetooth** → turn on "Save when car BT disconnects" → "Choose paired device".
3. **Settings → General → Permissions & battery**: tap "Allow background location" and choose **Allow all the time**, then "Turn off battery saving".

The spot is saved the moment the car is switched off, even with the phone screen off.

## 5. Bluetooth beacon (e.g. a Xiaomi thermometer)
Any device that keeps sending Bluetooth Low Energy signals works: an iBeacon, a Xiaomi thermometer (LYWSD03MMC), an old tracker.

1. Leave the device in the car, near the driver's seat.
2. **Settings → Bluetooth → Scan BLE devices**, holding the phone near it. The strongest one at the top is usually yours.
3. Allow background location and turn off battery saving, as above.

When you walk away from the car, the app notices the signal getting weak and saves the spot where you were **last next to the car**, not where you noticed you had left.

**Calibrate** (recommended once): Settings → Bluetooth → "Calibrate". Stand next to the car for 10 s, walk about 5 m away within 5 s, then stand still for 10 s. The app suggests three values; tap "Apply all".

**Test beacon signal** shows the live signal and the same decision the app makes in the background.

## 6. Finding your car
- Open the app: it shows the last parking spot, with the date and time at the top.
- **Auto find** (Settings → General → "Start finding when the app opens", on by default): turn it off and the app just stands by when opened. No flashing, beeps or vibration, and no floating arrow when you leave, which is handy when you only want to save a water source or an entrance. Finding starts when you pick a parking record or waypoint under History and confirm, or press **G** to navigate to the last parking spot. It keeps going if you switch to another app and come back, and returns to standby after it ends. Changing the switch takes effect the next time you open the app.
- **Same spot found automatically** (Settings → General → Parking history): when NTAG, car Bluetooth or the BLE beacon finds a position within the chosen distance (10–200 m, default 30) of the previous record, choose "Update time & place" (the new record replaces it), "Keep the earlier one" (the new record is dropped) or "Add a new one" (default). This is applied when recording finishes, so History may briefly show both. The P button and the "Park now" shortcut always add a record, and so does a detection where either record has no position. Only the horizontal position is compared, so different floors of the same place count as the same spot.
- **Arrow**: points to your car. Keep the phone flat for an accurate direction.
- **Flashing, beeps and vibration** get faster and stronger as you get closer.
- **Floor**: on phones with a barometer, it shows how many floors above or below you the car is.
- **Outside the app** (home screen, other apps, Google Maps): a floating arrow with the distance stays on screen. Drag it to move it, tap it to return, long-press it to stop.
- **G**: opens walking navigation in Google Maps.
- **History**: tap a record and confirm to find the car using that record.
- **Stop finding**: the "End" button, long-press the floating arrow, the notification, or just reach the car. It stops by itself after you stay next to the car for a few seconds (10 s by default).

## 7. Waypoints (entrance, restroom, water…)
Besides your car, you can save other places you want to find again, such as a park entrance, a restroom, a water source, a campsite or a viewpoint. Waypoints are kept separately and **never replace your parking spot**.

- **Add**: tap the **flag button** at the bottom right of the main screen (opposite the "P" on the left). Pick a category (Entrance, Restroom, Water, Campsite, Viewpoint, Other), add a name if you like, and tap "Save". Your current location is saved. You can also long-press the app icon and choose "Add waypoint".
- **View and go**: History → "Waypoints" tab. Tap a waypoint and choose "Go". The same guidance as finding your car leads you there: arrow, screen flashes, beeps, vibration, floating arrow and G navigation. The waypoint's name is shown at the top, and guidance stops by itself when you arrive.
- **Edit or delete**: tap a waypoint and choose "Edit" to change its category or name, or "Delete" to remove it. Long-press a waypoint to edit it directly.
- **Save a parking record as a waypoint**: History → parking tab, tap a record → "Details" → "Save as waypoint", pick a category, type a name and tap "Save". The location is copied and the parking record stays. Records without a location don't have this button.
- **Works offline**: the arrow only needs GPS, so it still leads the way in the mountains or anywhere without signal.
- Up to 99 waypoints are kept.

## 8. Other settings
- **General**: colour theme (Blue-Grey or Milk Tea, light or dark), language, permissions & battery, records to keep (1–99), same-spot handling, auto find, finding alerts (beep, beep in silent mode, volume, vibration, floating arrow), arrow style and colour, auto-stop at the car.
- **Bluetooth**: settings at a glance, car Bluetooth, beacon, calibration and the three departure values.
- **NTAG**: sticker settings.
- **Google**: optional Google Maps key, if you want to see a map inside the app. Without a key, the arrow and distance are shown instead.

## 9. Troubleshooting
- **Tapping the sticker does nothing**: the screen must be on and unlocked, and NFC turned on. The NFC area is usually on the upper back of the phone.
- **A Bluetooth-saved spot has no location**: background location is probably not set to "Allow all the time", or battery saving is still on. Some phone brands also need the app set to "Allow auto-start" or "No background restrictions".
- **The beacon saves too late**: raise the departure level (e.g. −75 dBm) or shorten the weak-signal time.
- **The beacon saves while you are still parked**: lower the level (e.g. −85 dBm) or lengthen the times.
- **Underground car parks**: GPS doesn't work underground. Save the spot before driving down if you can; the floor information still works.

Contact: https://caffee.gamer.free/

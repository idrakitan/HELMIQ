HELMIQ PWA STARTER — VERSION 0.1

WHAT THIS IS
A first-stage installable web app (PWA) that can be opened on iPhone/iPad Safari.
It includes:
- Request current device location
- Display GPS coordinates and accuracy
- Save emergency contacts locally on this device
- Prepare an SMS emergency message with a Google Maps location link

IMPORTANT LIMITATIONS
- This is not a native iOS App Store app.
- Location requires HTTPS and user permission. Wi-Fi-only iPads may provide less accurate location than cellular iPads with GPS.
- SOS opens the messaging app with a prepared message. The user must press Send. It does not silently send SMS.
- It does not yet connect to helmet hardware.
- It does not perform automatic crash detection.
- iOS Safari does not provide general Web Bluetooth support for connecting to an ESP32. Native Core Bluetooth development and testing will eventually require access to a Mac/Xcode workflow.
- Do not rely on this prototype for emergency response. In Malaysia, call 999 for emergencies.

HOW TO OPEN IT ON AN IPAD
1. Upload the contents of this folder to an HTTPS static hosting service that supports files (for example, a static site host).
2. Open the published HTTPS URL in Safari on iPad.
3. Tap Share > Add to Home Screen.
4. Open HELMIQ from the Home Screen and allow location access when prompted.

NEXT DEVELOPMENT PHASES
1. Host and test the PWA on an iPhone.
2. Add ride session controls and trip history.
3. Design the ESP32 BLE communication protocol.
4. Build native iOS app with Core Bluetooth and background location using Mac/Xcode access.
5. Integrate and validate IMU crash detection; add cancellation countdown and false-positive handling.
6. Build secure backend for alert delivery and contact management.

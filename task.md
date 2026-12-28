# Fix Teacher Attendance Camera and Remove Photo Upload Option

I want you to modify the existing Teacher App's Attendance Camera feature. First inspect the existing project, identify the camera-related issues, and implement the following changes.

## 1. Completely Remove Photo Upload Option

In the Teacher Attendance / Mark Attendance section:

- Remove the Upload Photo button.
- Remove the Choose from Gallery option.
- Remove the image picker functionality from the attendance capture screen.
- Remove any alternative that allows teachers to select an existing photograph from their device.
- Teachers must only be able to capture a live photograph using the in-app camera.
- Do not remove photo upload functionality from unrelated sections of the application if it is required elsewhere.

**Important:** Attendance must not be marked using an existing gallery photograph.

## 2. Fix the Existing Expo Camera Functionality

Currently, the camera is not working when testing the application through Expo.

Investigate the actual cause instead of simply changing the UI.

Check the following:

- Expo Camera package installation and compatibility with the existing Expo SDK.
- Correct use of `expo-camera`.
- Camera permission configuration.
- AndroidManifest permissions.
- Expo app configuration (`app.json` or `app.config.js`).
- Camera initialization and component lifecycle.
- Camera preview rendering.
- Front-camera initialization.
- Camera capture function and returned image URI.
- Runtime errors and device permission issues.
- Whether the application is being tested in Expo Go or a development build.

Fix all identified issues without replacing the existing application architecture.

Use the currently supported Expo Camera API compatible with the project's Expo SDK. Do not use deprecated camera APIs.

## 3. Required Camera Workflow

The expected workflow should be:

1. Teacher opens Mark Attendance.
2. Teacher clicks Capture Attendance.
3. App requests camera permission.
4. App requests foreground location permission.
5. App detects current GPS location.
6. Live camera preview opens.
7. Teacher captures a photograph.
8. App automatically adds:
   - Teacher name
   - Current date
   - Current time
   - Detected address
   - Latitude
   - Longitude
9. A preview of the geotagged photograph appears.
10. Teacher can Retake or Confirm Attendance.
11. On confirmation, the photograph is saved to Supabase Storage and attendance is recorded in the database.

## 4. Camera Screen UI

Keep the existing Teacher App design and styling.

The camera screen should contain:

- Live camera preview.
- Capture Photo button.
- Camera switching option, if supported.
- Current GPS location status.
- Location address.
- Latitude and longitude.
- Date and time.
- Clear permission and error messages.

After capturing, display:

- Geotagged photo preview.
- Retake button.
- Confirm Attendance button.

There must be NO Upload Photo or Choose from Gallery button.

## 5. GPS and Geotag Functionality

Continue using `expo-location` for GPS detection.

Automatically retrieve the current coordinates and readable address.

Permanently render the following details onto the final photograph:

- Teacher name
- Date and time
- Address
- Latitude
- Longitude

Store the same information separately in the Supabase attendance record.

Do not use hardcoded location data or manually entered coordinates. Do not implement geofencing.

If location permission is denied or GPS cannot be retrieved, do not allow attendance submission.

## 6. Backend Integration

Keep the existing Supabase integration.

After the teacher confirms attendance:

- Upload the final geotagged photograph.
- Save teacher ID.
- Save photo URL.
- Save latitude and longitude.
- Save readable address.
- Save capture timestamp.
- Save server submission timestamp.
- Save attendance type and status.

Prevent duplicate attendance submissions.

## 7. Testing and Verification

Test the actual camera functionality on a physical Android device.

Verify:

- Camera permission request works.
- Camera preview opens correctly.
- Capture Photo button works.
- Captured image is returned correctly.
- GPS permission works.
- Location is detected.
- Geotag is rendered onto the photograph.
- Retake functionality works.
- Confirm Attendance works.
- Image uploads successfully.
- Attendance record is saved successfully.

If Expo Go does not support a required native feature or the current configuration, identify that limitation and configure an appropriate Expo development build instead of leaving the camera broken.

## 8. Strict Instructions

- Do not redesign the Teacher Dashboard.
- Do not modify unrelated screens or features.
- Do not delete existing backend functionality.
- Do not create a second attendance system.
- Do not use a gallery picker for attendance.
- Do not show fake camera previews or dummy location data.
- Do not claim the camera is fixed without testing it.
- Fix the actual root cause and report what was changed.

**Expected result:** The Teacher App must have a fully working live camera attendance system with automatic GPS geotagging. Teachers can capture a new photograph only; selecting or uploading an existing photograph must not be possible in the attendance section.
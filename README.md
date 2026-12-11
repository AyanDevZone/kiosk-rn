# Passport kiosk check, React Native version

Here is a React Native project in TypeScript that handles this case. Confirms the traveller in front of a self-service kiosk.

Kiosk takes a photo, matches it, and calls a staff member if the check fails.

The matching runs in the FaceOnLive SDK, so the images stay on your own device or server.

## Setup

1. Run `npm install`.
2. Link the `face-recognition-sdk` module. Its README covers the native steps.
3. Start the app with `npx react-native run-android` or `run-ios`.

## Files

- `App.tsx`
- `package.json`

## Notes

Activation is a one-time call per launch. Cache the result instead of activating on every screen.

The engine docs are in the linked SDK repo. Start there if the output looks odd.

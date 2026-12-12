# A React Native take on marketplace meetup check

Lets two people confirm each other before a sale meetup. This repo is the React Native version (TypeScript).

Each party verifies a selfie in-app so both know the other matches their profile photo.

All the heavy lifting is the FaceOnLive engine. This code just feeds it images and reads the score.

## Build and run

1. Run `npm install`.
2. Link the `face-recognition-sdk` module. Its README covers the native steps.
3. Start the app with `npx react-native run-android` or `run-ios`.

## Files

- `App.tsx`
- `package.json`

## Worth knowing

Activation is a one-time call per launch. Cache the result instead of activating on every screen.

## Going further

A fuller orchestrated version (doc scan, match, liveness) is at https://github.com/faceonlive/idv-agent.

Rough edges are mine; let me know and I'll patch them.

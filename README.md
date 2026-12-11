# Campus ID check in iOS

Here is a iOS project in Swift that handles this case. Checks that a student using a campus service is the enrolled person.

Library, lab and exam access all send the same capture to one service.

The matching runs in the FaceOnLive SDK, so the images stay on your own device or server.

## How to run it

1. Make a new iOS app in Xcode and copy the Swift files in.
2. Add `facerecognitionsdk.framework` to the target as Embed & Sign.
3. Fill in the license in `Check.swift` and run on an iPhone.

## Files

- `Check.swift`

## Things to know

The engine calls are slow enough that they should never run on the main queue.

Not production code. Review the thresholds before you ship anything.

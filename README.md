# Magic 8 Ball · One answer per tap or shake

This small UIKit exercise connects two input paths to one randomized answer. The answer button and a completed shake both call `changeAnswer`.

## Two gestures, one behavior

```text
Ask button       ┐
                 ├→ changeAnswer → choose an image → update the view
Completed shake  ┘
```

The shared function makes the two inputs comparable. To check the motion path, put a breakpoint in the handler and count calls for one completed shake. The visible answer alone can be misleading because a second draw can repeat the first image.

## Implementation

Open [the Xcode project](Magic%208%20Ball.xcodeproj), inspect [the storyboard connections](Magic%208%20Ball/Base.lproj/Main.storyboard) and follow [the view controller](Magic%208%20Ball/ViewController.swift) into the image catalog.

Tap Ask or simulate a shake in a compatible iOS simulator. The controller chooses one of five images. Two consecutive answers can legitimately match. Other kinds of motion are ignored.

## Local check

```sh
swiftc -frontend -parse "Magic 8 Ball"/*.swift
```

## Verification and limits

The source parses and the five numbered image sets are present. These checks cover source and resources. Device input and the distribution of repeated draws were not tested.

A useful extension would make the choice of image injectable in a test. A fixed sequence could then verify that the button and motion path display exactly the same answers for the same draws.

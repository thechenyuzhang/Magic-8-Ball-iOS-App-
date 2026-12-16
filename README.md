# Magic 8 Ball • One answer per tap or shake

This small UIKit exercise connects two input paths to one randomized answer. The answer button and a completed shake both call `changeAnswer`.

## How it works

Open [the Xcode project](Magic%208%20Ball.xcodeproj), inspect [the storyboard connections](Magic%208%20Ball/Base.lproj/Main.storyboard) and follow [the view controller](Magic%208%20Ball/ViewController.swift) into the image catalog.

Tap Ask or simulate a shake in a compatible iOS simulator. The controller chooses one of five images. Two consecutive answers can legitimately match. Other kinds of motion are ignored.

## Offline check

```sh
swiftc -frontend -parse "Magic 8 Ball"/*.swift
```

## Results and limits

The source parses and the five numbered image sets are present. These checks cover source and resources. Device input and the distribution of repeated draws were not tested.

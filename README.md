# Magic 8 Ball · Did the shake register?

I made this UIKit exercise in 2018 to try a gesture beyond tapping. A shake is playful, but a visible Ask button also tells a first-time user how to get an answer. Both inputs lead to the same operation.

```text
Ask button       ┐
                 ├→ changeAnswer → choose an image → update the view
Completed shake  ┘
```

[The controller](Magic%208%20Ball/ViewController.swift) accepts only a completed `.motionShake` on the motion path. It draws an integer from 0 through 4 and adds one to select [`ball1` through `ball5`](Magic%208%20Ball/Assets.xcassets).

The same picture can appear twice. To tell a repeated answer from a missed gesture, put a breakpoint in `changeAnswer` and count calls for one tap and one completed shake. The Swift sources parse and all five image sets are present. Physical motion input and the distribution of answers remain untested.

In the same series, [Xylophone](https://github.com/thechenyuzhang/Xylophone-iOS-App) maps a fixed input to a sound and [Dicee](https://github.com/thechenyuzhang/Dicee-iOS-App) updates two random images together.

<details>
<summary>Try the gestures and parse the source</summary>

Open [the Xcode project](Magic%208%20Ball.xcodeproj) and inspect the [storyboard connections](Magic%208%20Ball/Base.lproj/Main.storyboard). In a compatible simulator, tap Ask and then simulate a shake. A deterministic test could supply a fixed image sequence to both paths.

```sh
swiftc -frontend -parse "Magic 8 Ball"/*.swift
```

</details>

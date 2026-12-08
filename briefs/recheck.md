# Brief: fixed check list (same checks on every device)

Read AGENT_BRIEF.md first: its tools, rules, safety rules and final report files all
apply. Only the mission changes. You do not explore and you do not follow your persona's
goal: you run the checks below, in this order, on YOUR device (keep its language, text
size and theme). Budget: about 60 actions. Do not report the "Already known" list.

Finish onboarding first with the shortest path (boat name "Test", boat type "Sailboat",
any marina, allow location). Note the boat type you chose.

For each check write one line in `results/<persona>/checks.md`:
`C03 | pass / fail / blocked | screenshots | what you saw, in one sentence`.
`fail` only if you saw it on a screenshot. `blocked` if you could not do a step (say
which). If a check fails, do it once more and write 2/2 or 1/2.

## Checks
- C01 Arming. Anchor tab: Drop Anchor, then start the alarm. Note the time. With the
  header showing live coordinates, the watch must leave "Waiting for GPS" and show the
  boat inside the circle within 2 minutes. Take a screenshot at 30 s, 60 s and 120 s.
- C02 Radar. While armed, the Anchor radar / circle view shows the anchor, the circle
  and the boat (not an empty white box). Map tiles missing is fine.
- C03 Armed after return. While armed, leave the app for 60 s (Android: `adb shell input
  keyevent KEYCODE_HOME`, then open the app again from the launcher; iOS: `bash
  scripts/ios/gesture.sh relaunch`). On return, the headline, its colour and any GPS
  message must agree: never a green "Inside Circle" next to "Lost GPS" or "position
  unknown".
- C04 Disarm. Stop the alarm (hold if it asks). It stops on the first try. Right after,
  tap another control on the Anchor screen (for example the radius): the tap must work
  within 2 s, and must not be lost for longer.
- C05 Radius limits. Set the radius to its minimum and its maximum: the number, its unit
  and the circle all change together.
- C06 MOB. Open MOB and mark a position once. A position (coordinates) and a time must
  appear within 10 s. Then clear it.
- C07 Safety buttons. Open the Safety / SOS screen. Take 3 screenshots 5 s apart without
  touching: Mayday, Pan-Pan and Call 112 must stay at the same place (compare the
  centres in the element list). Do not send anything.
- C08 Home verdict. On Home, write down the verdict badge (for example GOOD TO GO), the
  daylight / sunset line and the device time (`adb shell date` on Android). The badge
  must not say go while the text next to it says it is after sunset.
- C09 Same place, same numbers. Compare gust on Home and on Weather for the same hour,
  and the Anchoring and Shelter scores for your bay. Write down the numbers. A
  difference with no explanation on screen is a fail.
- C10 Units. Settings: choose Imperial. Go back to Home, then open the alarm setup on
  Anchor: radius and distances must not stay in metres. Set units back afterwards.
- C11 Sharing default. Settings: "Share My Anchorages" (or similar) must be OFF before
  you touch it. Do not turn it on.
- C12 Boat type kept. Leave the app and come back (as in C03). Open the Boat screen: the
  boat type from onboarding is still there.
- C13 Places header. Open Places: no "No place data" message above a list that has
  places in it.
- C14 Text size. Only if your device has a text size above normal: compare one body text
  and the tab labels with the system status bar clock. Do they look enlarged?
- C15 Landscape, Android only. Run `adb shell settings put system accelerometer_rotation
  0` then `adb shell wm user-rotation lock 1`. Check with `adb shell dumpsys window |
  grep -m1 mCurrentRotation`. If it did not rotate, try `adb shell settings put system
  user_rotation 1` and open the app again from the launcher. If it still shows portrait
  after both, write `blocked` with the dumpsys line. If it rotates: look at Home, Anchor
  (are the buttons clear of the tab bar?) and Safety. Then go back: `adb shell wm
  user-rotation lock 0`.

Anything else you notice goes in `issues`, as usual, but finish the checks first.

## Report
Same two files as AGENT_BRIEF.md, plus `checks.md`. Start `report.md` with the table of
checks. In `findings.json` add `"checks": {"C01": "pass", "C02": "fail", ...}` next to
`issues`, and for each failed check one entry in `issues` with its `screens`.

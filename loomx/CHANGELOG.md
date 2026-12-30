# Loomx controller firmware changelog

The server build adds an entry here for every release. It takes the title of each
merged pull request, or the first line of each commit.

## 1.0.37 (2026-12-30)

- Open the update screen straight from a link in Apollo

## 1.0.36 (2026-12-30)

- Edit the node name from the home page, access point follows it
- Wi-Fi networks show right away and refresh by themselves
- Default access point password is now loomx1234, boards already set up keep theirs
- Access point password is only changed when one is typed
- Settings pages load when a node name or password contains quotes
- The loading spinner is visible again
- Keep the LED type list open on the outputs page until a choice is made
- Add white LED, off refresh and All outputs controls to the outputs page
- Set the global settings apart from the single outputs

## 1.0.35 (2026-12-29)

- New SM16714PHT RGBW and RGB LED types, with adjustable LED current
- LEDs past the set count stay dark on SM16714PHT outputs, up to 512 per output
- Every board opens on the Loomx page instead of the WLED welcome screen
- More space around the output buttons
- VX4 temperature sensor keeps reading while LEDs are busy

## 1.0.34 (2026-12-27)

- Same firmware as 1.0.33, built a second time

## 1.0.33 (2026-12-27)

- Tests, Identify and color calibration light every output, also when the board had one segment per output
- A home test ends an output test that is still flashing
- Buttons for 10 pixels up or down on each output
- LEDs removed by a lower count receive black twice, also with parallel outputs
- Outputs follow each other on a freshly erased board instead of all starting at pixel 0
- Removing an output sets it to 0 pixels, so the board saves it and later changes

## 1.0.32 (2026-12-22)

- First VX8i firmware, for the QuinLED Dig-Octa Brainboard-32-8L v4

# Simulator notes and traps

The simulator's automation API is documented by Even in the official `everything-evenhub` plugin (skills `test-with-simulator` and `simulator-automation`). Use those as the reference. This page only adds what matters for a simulated-user run and the traps we hit on simulator 0.9.5 (December 2026). Check them again on newer versions.

## Start and stop
```bash
evenhub-simulator --automation-port 9898 "http://localhost:5173/"
```
- If the simulator is installed in the project, the binary is `./node_modules/.bin/evenhub-simulator`.
- Run it in the background and wait until `curl -s localhost:9898/api/ping` answers (about five seconds).
- The plugin URL, including any developer switches in its query string, is fixed at launch. To change the starting state, stop the simulator and start it again.

## Input (`POST /api/input`, JSON body `{"action": "..."}`)
| What the wearer does | action |
|---|---|
| Press | `click` |
| Double press | `double_click` |
| Swipe | `up` / `down` |
| Tap then long press (contextual menu) | `context_menu` |

`context_menu` toggles the menu; it does not perform the gesture. Whether a real tap then long press is easy to do is [hardware-only].

## Looking
- Lens: `GET /api/screenshot/glasses`
- Phone page inside the simulator: `GET /api/screenshot/webview` (view only; you cannot type into it)
- Console: `GET /api/console`

## Traps that produce false findings
- **The lens can update a few seconds late.** In our runs a screenshot taken right after an input often showed the old screen. Wait about three seconds before judging, or you will report "pressing does nothing" when it did. Real response time is [hardware-only].
- **Don't judge blinking or animation from one screenshot.** Take a burst and count how many distinct frames you got:
  ```bash
  mkdir -p "$TMPDIR/blink"
  for i in $(seq 1 30); do curl -s localhost:9898/api/screenshot/glasses -o "$TMPDIR/blink/$i.png"; sleep 0.5; done
  md5 -q "$TMPDIR"/blink/*.png | sort | uniq -c    # Linux: md5sum ... | cut -d' ' -f1 | sort | uniq -c
  ```
  One hash means nothing changed in those 15 seconds. Open one frame per hash to see which way it changed.
- **A double press may close the plugin with no confirmation.** On hardware, `shutDownPageContainer(1)` shows a system exit dialog; in our runs the simulator just went blank. Do exit scenes last for each persona and restart the simulator before the next one.
- **The browser tab is not the phone.** A separate browser tab at phone size shows the phone page well, but it does not talk to the simulator's glasses. Sign in or change a setting there and the lens will not follow.
- **Things you cannot reproduce:** large system text, low power mode, a locked phone in a pocket, switching to another plugin, the wear sensor, Bluetooth delay. If a finding depends on one of these, label it [inferred] or [hardware-only].

## Phone page in a browser
- Use a phone-sized viewport (about 375×812).
- Screenshots taken by a browser tool are usually not saved into your results folder automatically. Copy them into `shots/`.
- Use only developer switches or test accounts. Never type a real email address, and only read a checkout page.

## What each kind of scene can show
- **Setup and settings scenes:** you can judge the phone page itself. Whether the change reaches the glasses is [hardware-only] unless the simulator's own web view shows it.
- **Glasses off, other plugin, phone locked:** you can judge the cues on screen. The real behavior is [hardware-only].
- **Money scenes:** check three places, because people look in all three: the phone page, the public sales or pricing page (read only), and the receipt email ([hardware-only] unless the developer shows you one).

# Spotify Now Playing Display

A responsive, lightweight, and hardware-accelerated Spotify "Now Playing" display and bedside flip clock built entirely with HTML, CSS, and Vanilla JavaScript (no backend required).

## Live Site: https://zachariags.github.io/Now-Playing-Web/

Turn an unused PC monitor, old iPad, Amazon Kindle Fire, or dedicated digital picture frame into an always-on music display that smoothly transitions into a low-glare bedroom flip clock when nothing is playing.

### Features
* **Immersive Now Playing UI:** Full-screen blurred and slowly rotating background that adapts to the current album art, with dedicated landscape and portrait layouts and smooth scrolling marquees for long song titles and artist names.
* **Seamless Cutout Clock (Landscape):** A subtle, low-contrast clock cut directly into the darkening overlay behind the album art and track info. It uses a dynamically centered circular colon, a 5% visibility floor so it stays faintly readable over solid black album covers, and cross-device DOM baseline matching so the digits line up cleanly with the idle flip clock on any screen or system font.
* **Bedroom Flip Clock & Scheduled Night Mode:** When Spotify is paused or idle, the display crossfades over `1s` into a 12-hour split-flap clock (no AM/PM, no leading zero on hours) with a `1s` 3D flip animation. **Dim Red** night mode activates automatically from **12:00 AM – 7:00 AM** and returns to full brightness at **7:00 AM**.
* **Potato Ready:** Optimized for low-power tablets and digital picture frames:
  * Downloads Spotify's smallest (`64×64`) thumbnail for the background and applies a 3-pass box blur once per track change on an offscreen canvas — eliminating live per-frame `blur()` passes.
  * Pre-renders the cutout clock overlay onto a static `<canvas>` at most once per minute instead of compositing a live SVG mask over the spinning background.
  * Runs scrolling marquees on the GPU compositor via CSS transitions (zero `requestAnimationFrame` loops).
  * Pauses background rotation and clears marquees when idle in Clock Mode, and applies `will-change` hints only during active transitions and flips.

---

### Touch & Gesture Controls

**While Playing (Spotify View)**
| Gesture | Action |
| :--- | :--- |
| **1-finger tap** | Play / Pause |
| **Swipe left / right** | Next / Previous track (short cancelled swipes bounce back) |
| **2-finger tap** | Cycle playback mode: `None` → `Shuffle` → `Shuffle & Loop` → `Loop` |

**While Idle (Flip Clock View)**
| Gesture | Action |
| :--- | :--- |
| **1-finger tap** | Resume Spotify playback |
| **2-finger tap** | Manually toggle between Full Brightness and Dim Red night mode (persists until toggled again or the next `12:00 AM` / `7:00 AM` boundary in `auto` theme) |

*(Horizontal swipes are disabled in Clock Mode to avoid accidental triggers.)*

---

### URL Parameters (Automation)
You can append optional query parameters to control the view and theme directly from kiosk automations (the base URL with no parameters stays in `auto` / `auto` mode):

| Parameter | Values | Default | Behavior |
| :--- | :--- | :--- | :--- |
| `view` | `auto` \| `clock` \| `spotify` | `auto` | `auto` shows Spotify when playing and the Flip Clock when idle. `clock` locks the Flip Clock on (works without logging into Spotify). `spotify` keeps the Spotify viewer on even when idle/paused. |
| `theme` | `auto` \| `light` \| `dark` | `auto` | `auto` dims to red from `12:00 AM – 7:00 AM`. `light` starts at full brightness. `dark` starts in Dim Red night mode. *(2-finger tap still overrides manually until reloaded.)* |

**Examples:**
* Default automatic mode: `https://zachariags.github.io/Now-Playing-Web/`
* Standalone dark bedside clock (no login required): `https://zachariags.github.io/Now-Playing-Web/?view=clock&theme=dark`
* Always-on bright clock: `https://zachariags.github.io/Now-Playing-Web/?view=clock&theme=light`
* Always-on Spotify view: `https://zachariags.github.io/Now-Playing-Web/?view=spotify`

---

### Running on a Tablet / Digital Picture Frame
This project was originally built to give an old Amazon Kindle Fire 7 a second life and also runs smoothly on larger digital picture frames:
1. Install a kiosk browser (such as **Fully Kiosk Browser**).
2. Set the **Start URL** to `https://zachariags.github.io/Now-Playing-Web/` (or include `?view=` / `?theme=` parameters for scheduled automations).
3. Log in with your Spotify account and enable full-screen mode.

*Note: On older Kindle or Android devices with outdated certificate stores, enable "Ignore SSL Errors" in your kiosk browser settings (or host via Cloudflare Pages) if connections fail.*

---

### Screenshots

#### Spotify View (Landscape)
![Spotify Landscape Mode with Cutout Clock](screenshots/spotify-landscape.png)

#### Flip Clock (Full Brightness)
![Flip Clock Day Mode](screenshots/flip-clock-day.png)

#### Flip Clock (Dim Red Night Mode)
![Flip Clock Night Mode](screenshots/flip-clock-night.png)

#### Spotify View (Portrait)
![Spotify Portrait Mode](screenshots/spotify-portrait.png)

# Password Practice

**A single-file lock-screen simulator for memorizing your password or PIN by typing it from memory.**
Works on phones and desktops in any modern browser — completely offline, with no server, no accounts, no dependencies and no logging.

<table>
  <tr>
    <td align="center"><img src="ss-1.png" width="230" alt="Setup screen: lock screen style choice and password field"><br><sub>Choose Samsung / iPhone / Pixel style</sub></td>
    <td align="center"><img src="ss-2.png" width="230" alt="Typing the practice password with a strength bar"><br><sub>Enter the password you want to practice</sub></td>
    <td align="center"><img src="ss-3.png" width="230" alt="Unlocked screen with practice stats"><br><sub>Unlocked! Stats: correct · wrong · streak</sub></td>
  </tr>
</table>

---

## What is this?

Typing a new password a few times helps you remember it — and practicing on a realistic lock screen is even better, because that is the exact context you will use it in.

**Password Practice** turns your browser into a simulated phone lock screen. You enter a password once, pick the lock-screen style you are most familiar with, and then practice unlocking it from memory. It shows immediate right/wrong feedback and tracks your progress until you have mastered it.

Designed first for phones (it fills the screen and uses the real on-screen keyboard), it also works on desktop with mouse and physical keyboard.

---

## Features

- **Three lock-screen styles** — **Samsung**, **iPhone** and **Pixel**, each with its own layout, fonts, status bar, lock badge, error messages and unlock animation.
- **PIN keypad mode** — if your password contains only digits, you get an authentic numeric keypad: Samsung has a 3×4 keypad with letters and an **OK** button; iPhone and Pixel submit automatically when the last digit is entered.
- **Full keyboard mode** — if your password contains letters or symbols, the page uses your device's real on-screen keyboard (or your computer keyboard). Progress is shown with passcode dots.
- **Realistic feedback** —
  - Correct: the lock opens, the screen shows **Unlocked**, and the dots light up green.
  - Wrong: the dots shake and a style-appropriate message appears (*"Wrong Passcode. Try Again."*, *"PIN incorrect. Try again."*, *"Wrong PIN. Try again."*, …).
- **Practice HUD** — tracks **correct**, **wrong** and current **streak**; progress phase moves from *practicing* → *getting there* (streak ≥ 3) → *mastered* (streak ≥ 5).
- **Password strength meter** — while setting up your password, a bar rates its length, uppercase, digits and symbols.
- **Custom wallpaper** — use the built-in default background or pick any image from your device; it is blurred and tinted per theme like a real lock screen.
- **Live status bar** — real clock, date, and battery level (on browsers that support the Battery Status API), with signal and carrier icons.
- **Fullscreen** — double-tap (double-click) anywhere to enter fullscreen; safe-area aware for notched phones and follows the on-screen keyboard.
- **Physical keyboard support** — on desktop, type digits directly, **Backspace** to delete, **Enter** to submit, **Esc** to clear, or type letters/symbols normally.
- **Private by design** — your password stays in memory for the session only; it is **never** saved to `localStorage`, never logged, and nothing is ever sent over the network. The only saved preference is the chosen lock-screen style.
- **Single file** — `practice.html` contains all HTML, CSS, JavaScript and the default wallpaper; no external fonts, scripts or CDNs.

---

## Usage

1. **Download** [`practice.html`](practice.html) — or grab it from the [Releases](../../releases) page.
2. **Open it** in any browser (Chrome, Safari, Firefox, …) on your phone or computer. No web server is needed.
3. On the setup screen:
   - pick a **lock-screen style**: Samsung, iPhone or Pixel;
   - optionally choose a **wallpaper** (*Change wallpaper*);
   - type or paste the **password/PIN** you want to practice (the eye icon shows/hides it);
   - press **Start practicing**.
4. Type the password from memory on the simulated lock screen:
   - **Digits only** → use the on-screen PIN keypad (Samsung: press **OK** to submit; iPhone/Pixel: auto-submits on the last digit).
   - **Letters or symbols** → your device's keyboard opens; press **Enter / Go** to submit.
5. Repeat until the HUD shows **mastered** (5 correct in a row). Wrong attempts reset the streak; just keep going.

> **Tip:** On a phone, open the page and use *Add to Home Screen* (or double-tap) for a full-screen lock-screen feel. Turn the screen brightness up and hold the phone like you normally would when unlocking it.

### Controls reference

| Action | PIN mode | Text / password mode |
|---|---|---|
| Enter characters | Tap keypad digits / physical number keys | Device keyboard / physical keyboard |
| Delete last character | Keypad ⌫, bottom chevron, or Backspace | Keyboard backspace |
| Submit | **OK** (Samsung) or automatic (iPhone/Pixel); Enter works in all themes | Enter / Go |
| Clear entry | **Cancel** (or Esc) | Cancel (or Esc) |
| Emergency button | Shows a playful "unavailable in practice" notice | Same |
| Fullscreen | Double-tap / double-click the screen | Same |

---

## How it works

`practice.html` is a self-contained web page:

- The selected theme sets `data-theme` on the screen/body, switching the CSS for the status bar, lock icon, typography, keypad, blur/scrim and error text.
- PIN passwords (all digits) use the built-in keypad; anything else focuses a hidden text field so the phone's native keyboard appears. In both cases the typed value is only compared against the goal password in memory on submit.
- On a correct entry the screen enters the `unlocked` state, the lock icon changes to open, and the entry is cleared after a short delay. On a wrong entry the dots shake, the error message shows, and the streak resets.
- Stats are kept in JavaScript variables for the current session; the theme choice is stored in `localStorage` under `mp_theme`. No password material is ever written anywhere.

---

## Privacy

Everything runs locally in your browser. The password you enter is used only to compare against your practice attempts and disappears when you close or reload the page. There are no network requests, analytics, cookies or external resources.

---

## Releases

| Version | Asset | Notes |
|---|---|---|
| **3.0** | [`practice.html`](../../releases/latest) | Unified mobile lock-screen experience: Samsung / iPhone / Pixel styles, PIN keypad + native keyboard, wallpapers, stats HUD |
| 2.0 | `mobile-practice.html` | Previous mobile version |
| 1.0 | `desktop-practice.html` | Original minimal desktop version |

Ready-to-use files are attached to each release on the [Releases](../../releases) page. Download the latest `practice.html` and open it in your browser.

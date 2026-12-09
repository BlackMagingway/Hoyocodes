# &#x1F31F; Hoyocodes !

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://opensource.org/licenses/MIT)

**Hoyocodes** is a fast, responsive, and aesthetically pleasing Progressive Web App (PWA) that automatically fetches and manages the latest active redemption codes for all major HoYoverse games. 

&#x1F517; **Live Website:** [BlackMagingway.github.io/Hoyocodes](https://blackmagingway.github.io/Hoyocodes/)

&#x1F50B; **Beta Website:** [BlackMagingway.github.io/Hoyocodes](https://blackmagingway.github.io/Hoyocodes/beta)

&#x1F4BF; **Legacy Website:** [BlackMagingway.github.io/Hoyocodes](https://blackmagingway.github.io/Hoyocodes/legacy)

---

## &#x1F3AE; Supported Games

The app dynamically fetches codes for the following titles using the [Ennead API](https://api.ennead.cc/):
- &#x1F343; **Genshin Impact**
- &#x1F686; **Honkai: Star Rail**
- &#x1F4FA; **Zenless Zone Zero**
- &#x2604;&#xFE0F; **Honkai Impact 3rd**
- &#x2696;&#xFE0F; **Tears of Themis**
- &#x1FA90; **Petit Planet**

<img width="1129" height="787" alt="Screenshot_2026-09-05-23-40-19-646_com android chrome" src="https://github.com/user-attachments/assets/7d8d24dc-0def-4fe4-bf0b-e995416c027f" />

---

## &#x2728; Key Features
![Screenshot](assets/newscreenshot.jpg)

### &#x1F3A8; UI & Design
- **Glassmorphism Aesthetics:** Clean, modern interface with blurred backgrounds and smooth transitions.
- **Dynamic Theming:** Choose between **Light**, **Dark**, and **AMOLED** modes.
- **Adaptive Color Palettes:** The UI accent colors dynamically shift to match the aesthetic of the currently selected game (e.g., Genshin Blue, Star Rail Pink/Red, ZZZ Purple, Petit Planet Teal).

### &#x2699;&#xFE0F; Functionality
- **Smart Redemption Tracking:** Click a code to seamlessly mark it as redeemed. Redeemed codes are crossed out and dimmed.
- **Hide Redeemed:** Toggle a setting to completely hide codes you've already claimed, keeping your feed clutter-free.
- **One-Click Actions:** Directly opens the official HoYoverse redemption website with the code pre-filled, or provides a quick-copy button for in-game-only redemptions (like Honkai Impact 3rd).

### &#x1F4BE; Data Management
- **Custom Game Preferences:** Only play Genshin and ZZZ? You can hide the other games and rearrange the tab order to your liking.
- **Cloud/Local Sync:** Export your settings and redeemed code history as a JSON string, allowing you to import and sync your data across different browsers or devices.
- **Fully Offline Capable:** Built with Service Workers to ensure fast load times and PWA installability on mobile devices.

---

## &#x1F680; How it Works (Under the Hood)

Hoyocodes is built entirely with **Vanilla Web Technologies** (HTML, CSS, JS)&#x2014;no heavy frameworks like React or Vue. 
- **Storage:** All user preferences, theme settings, and redeemed codes are saved locally using the browser's `localStorage` API. No databases or backends are required, ensuring complete user privacy.
- **Fetching:** On load, the app concurrently fetches data from the Ennead public API for all visible games and dynamically renders the DOM elements.

---

## &#x1F6E0;&#xFE0F; Local Development

Want to modify the site or test it locally? It's incredibly simple since it's a static site.

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/heartlog/Hoyocodes.git](https://github.com/heartlog/Hoyocodes.git)

 * Navigate to the directory:
   cd Hoyocodes

 * Run a local server:
   You can use VS Code's "Live Server" extension, or run a simple Python server:
   python -m http.server 8000

 * Open in browser:
   Navigate to http://localhost:8000


## &#x1F91D; Contributing
Contributions, issues, and feature requests are welcome!
If you have an idea to improve the app:
 * Fork the project
 * Create your feature branch (`git checkout -b feature/AmazingFeature`)
 * Commit your changes (`git commit -m 'Add some AmazingFeature'`)
 * Push to the branch (`git push origin feature/AmazingFeature`)
 * Open a `Pull Request`

## &#x1F464; Author
heartlog
 * &#x1F419; GitHub: [@heartlog](https://github.com/heartlog/)
 * &#x1F310; HoYoLAB: [My HoYoLAB Profile](https://m.hoyolab.com/#/accountCenter/postList?id=449295506)

## &#x1F4DD; License
This project is open-source and available under the standard `MIT License`.

&#xA9; 2026 [heartlog](https://github.com/heartlog)


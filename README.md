![After Hours — Aditya Gaurav’s interactive portfolio](screenshots/banner.png)

<p align="center">
  <strong><a href="https://after-hours-itsyouradi.netlify.app/">Enter After Hours</a></strong> &nbsp; · &nbsp;
  <a href="https://after-hours-itsyouradi.netlify.app/#game">Play Orbit Shift</a> &nbsp; · &nbsp;
  <a href="https://after-hours-itsyouradi.netlify.app/#work">Selected work</a> &nbsp; · &nbsp;
  <a href="#on-a-phone">Mobile gallery</a>
</p>

I’m Aditya Gaurav, a full-stack developer and ethical hacker in Hyderabad. I built **After Hours** around a single 3D pilot. Scroll through my work and the pilot changes tools as you move from planet to planet. At the asteroid belt, you take the controls.

[![A glowing red orbit around Earth on the opening screen of After Hours](screenshots/home.webp)](https://after-hours-itsyouradi.netlify.app/)

Choose **Sound on** or **Sound off** at the entrance. Scroll to travel between chapters, or use **Index** to jump straight to one.

## 01–02 · Development and security

The pilot opens a laptop near the Moon. Drag to turn the model or tap for a wave. As Mars comes into view, the pilot trades the laptop for a shield.

| [Development](https://after-hours-itsyouradi.netlify.app/#development) | [Security](https://after-hours-itsyouradi.netlify.app/#security) |
| :---: | :---: |
| ![The pilot working on a laptop above a blue planet](screenshots/development.webp) | ![The same pilot holding a luminous shield beside Mars](screenshots/security.webp) |

## 03 · Orbit Shift

[Fly through the asteroid belt](https://after-hours-itsyouradi.netlify.app/#game). Collect blue oxygen bubbles, dodge rockets and keep your pickup streak going. Gold arrows double pickup points for three seconds. Green shields absorb collisions for four seconds.

[![Orbit Shift in flight with oxygen, a shield and a speed boost active](screenshots/flight.webp)](https://after-hours-itsyouradi.netlify.app/#game)

| Action | Controls |
| --- | --- |
| Steer | A / D, left / right arrows, tap a lane or swipe |
| Change speed | Hold W or ↑ to accelerate, S or ↓ to brake |
| Start, pause or resume | Space while the game has focus |
| Leave the game | Scroll away to pause or select **View work** to skip it |

<details>
<summary><strong>See the entry and game start screens</strong></summary>

| Sound choice | Ready to fly |
| :---: | :---: |
| ![Entry screen with the AG monogram and sound choices](screenshots/entry.webp) | ![Orbit Shift before launch, showing the oxygen, shield and boost items](screenshots/game.webp) |

</details>

## 04 · Selected work

Hover over a project or focus it with the keyboard. The pilot picks up a matching prop, like the camera for Eraf Photography. [Open the project viewer](https://after-hours-itsyouradi.netlify.app/#work), use **←** and **→** to browse and **Esc** to close.

| Project list | Project viewer |
| :---: | :---: |
| ![The pilot holding a camera next to Eraf Photography](screenshots/work.webp) | ![Photography project preview with navigation between projects](screenshots/project.webp) |

## 05–07 · About, experience and contact

Visit [About me](https://after-hours-itsyouradi.netlify.app/#about) for the Hyderabad globe and local time. Expand a role in [Experience](https://after-hours-itsyouradi.netlify.app/#experience) to see its matching prop. The final [Contact](https://after-hours-itsyouradi.netlify.app/#contact) chapter links to my social profiles.

| About me | Experience |
| :---: | :---: |
| ![A globe and a Hyderabad marker beside Saturn](screenshots/about.webp) | ![An expanded developer role alongside the pilot and laptop](screenshots/experience.webp) |

## On a phone

<table>
<tr><th width="33%">Home</th><th width="33%">Orbit Shift</th><th width="33%">About</th></tr>
<tr>
<td valign="top"><a href="screenshots/mobile-home.webp"><img src="screenshots/mobile-home.webp" alt="Earth and the chapter menu on a phone"></a></td>
<td valign="top"><a href="screenshots/mobile-game.webp"><img src="screenshots/mobile-game.webp" alt="Vertical flight course with touch controls"></a></td>
<td valign="top"><a href="screenshots/mobile-about.webp"><img src="screenshots/mobile-about.webp" alt="Mobile About chapter with the pilot beside Saturn"></a></td>
</tr>
</table>

## How it works

Three.js animates one articulated model across the portfolio and the game. Web Audio generates the music, typing sounds and flight effects after you opt in. You can pause ambient motion or mute sound in the header. Browsers without WebGL 2 get a still pilot and a simpler course. Your best score stays in your browser.

Planet textures by [Solar System Scope](https://www.solarsystemscope.com/textures/) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), projected, rotated, lit and color graded for the site. Motion and chapter layout take inspiration from [Yogi Suria](https://ysuriadesign.co/). [Full credits](https://after-hours-itsyouradi.netlify.app/credits.txt).

This repository is a public tour. The source and build files stay private.

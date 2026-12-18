# Babylon 5 – Defend The Station

Körökre osztott, űrcsatás védekezős játék a Babylon 5 világában; böngészőben, telefonon (PWA) és offline is fut. Élő változat: GitHub Pages (lásd README).
Nyelv: dokumentáció, commitüzenet magyarul; a játék felülete magyar és angol (`js/i18n.js`).
**A repó nyilvános:** e-mail-cím, gépnév, hostname, jelszó, személyes adat nem kerülhet bele.

## Technika

- Vanilla JavaScript (klasszikus scriptek, nincsenek modulok), HTML5 Canvas 2D, WebAudio; nincs build-lépés, nincs függőség.
- Futtatás: `index.html` megnyitása (vagy `Inditas.bat`); szerverrel: `node serve.js`, majd http://localhost:5500.
- Felépítés és kiadás: README „Felépítés”. Kiadáskor a `js/version.js` `APP_VERSION` és a `sw.js` `VERSION` (`b5dts-v<szám>`) együtt növelendő, különben a telepített app nem frissül.
- Fejlesztői segédek: `tools/` (autoplay, wave-stats, duel-sim: a böngésző konzoljában futnak). Automata tesztcsomag nincs.

## Munkarend

Közös skillek: `csapat-munkarend`, `folytatas`. Az állapot: `docs/ALLAPOT.md`; nincs `docs/TASKS.md`, a projekt kész.
Döntések: `docs/decisions.md` – munka előtt olvasd; F-sorral ellentétes lépés csak kérdés után.

Munkarend-frissítések: F1–F21-ig alkalmazva (2026-12-18; F21: a TASKS.md 25 KB alatt; nem vonatkozik: F2 nincs fő ágens-specifikus szabály, F3, F4 (tools-lista), F6, F11 nincs ágensfájl, F5 csak a .gitignore-sor, F13, F15 nincs aktív fázis, F19–F20 nincs üzenőfal, egy gép; opcionális, nem kell: F7–F10, F12, F14, F16, F17)

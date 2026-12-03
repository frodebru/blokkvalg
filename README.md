# Fagvalg – tilbud per blokk

Side for å sette sammen fagtilbudet for Vg2 og Vg3 (fem blokker, nedtrekksliste per fag, antall grupper og plasser) og vise det til ledergruppen. Valgene lagres i en delt database (Firebase Firestore), så alle som har tilgang ser de samme valgene live.

## Filer
- `index.html` – hele siden
- `firebase-config.js` – oppsett for din Firebase (fylles inn under)
- `firestore.rules` – tilgangsregler som limes inn i Firebase

## Oppsett (ca. 10 minutter)
1. Gå til https://console.firebase.google.com og lag et prosjekt (Analytics kan være av).
2. **Build → Firestore Database → Create database** (production mode, region i Europa).
3. **Build → Authentication → Get started → Sign-in method → Google → Enable.**
4. **Authentication → Settings → Authorized domains → Add domain:** `DITTBRUKERNAVN.github.io`.
5. **Firestore → Rules:** lim inn innholdet i `firestore.rules`, bytt ut e-postadressene med dem som skal ha tilgang, og trykk Publish.
6. **Project settings → Your apps → Web (`</>`)**: registrer en web-app og kopier `firebaseConfig` inn i `firebase-config.js`.
7. Legg filene i repoet og slå på GitHub Pages (Settings → Pages → Deploy from a branch → `main` / root).

## Bruk
- Åpne siden og trykk **Logg inn for å dele** (Google-konto). Står det «Delt – endringer vises live» øverst, er du koblet til.
- Uten innlogging, eller uten utfylt `firebase-config.js`, lagres valgene bare lokalt i nettleseren.
- Bare e-postene i reglene kan lese og endre dataene.

## Tilpasning
Fagene ligger i objektet `D` i scriptet (`[navn, programområde, info]`), dagens tilbud i `CUR` og blokktitlene i `TITLES`.

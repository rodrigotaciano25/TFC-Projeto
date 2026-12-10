# FBTTS Mobile (TFC-Projeto)

Mobile client of **FBTTS – Football BeTTing Strategies**, built as my bachelor's final project in Computer Engineering at Universidade Lusófona (2023–2024). It extends the FBTTS web platform and lets users browse leagues, view matches and follow betting strategies. The REST API it talks to is in [fbtts](https://github.com/rodrigotaciano25/fbtts).

The UI is in Portuguese.

## Features

- Login against the backend with **JWT**; the token is kept in `AsyncStorage` and sent on later requests.
- **Dashboard** with the user's betting methods (strategies), loaded from the API.
- **Leagues** list from the API, and a league detail screen with the league table.
- **Matches of the leagues** and a **strategy view** for each method.
- **Match detail**: information, statistics, goal statistics, head-to-head and a timeline.
- **Usage credits**: the drawer shows the remaining credits, and opening "today's matches" spends one (freemium model, enforced by the backend).
- Drawer and stack navigation, plus a profile and a support screen.

## Tech stack

React Native with Expo, React Navigation (drawer and stack), Axios, AsyncStorage, React Native Paper / Elements, react-native-chart-kit and react-native-svg.

## Getting started

### Requirements

- Node.js and npm
- The [fbtts](https://github.com/rodrigotaciano25/fbtts) backend running (login needs it)
- An Android emulator, an iOS simulator or the Expo Go app

### Run

```bash
npm install
npm start
```

### Backend address

The API address is set in `config.js`:

```js
export const BASE_URL = 'http://10.0.2.2:8080/auth';
export const BASE_URL2 = 'http://10.0.2.2:8080/';
```

`10.0.2.2` is how the Android emulator reaches `localhost` on your computer. On a physical device or iOS simulator, use your computer's IP address instead.

### Sample data

`JSON/` holds sample league and match data. The match detail screens and the league detail screen read it directly. The backend also serves it: start [fbtts](https://github.com/rodrigotaciano25/fbtts) with `FBTTS_DATA_DIR` pointing at this folder to get the `/leagues` and `/methods` data used by the dashboard and the league list.

## Project structure

```
App.js            entry point (AuthProvider + navigation)
config.js         backend URLs
context/          AuthContext: login, logout, stored session and credits
routes/           drawer, stack and auth navigators
screens/          Splash, Login, Dashboard, Ligas, LigaDetalhe, JogosDasLigas, JogoDetalhe, VerEstrategia, Perfil, Suporte
components/       match-detail and shared UI components
services/         helpers for the stored user data
JSON/             sample data
assets/           images
```

## Known limitations

- The backend address is hardcoded in `config.js` instead of coming from environment configuration.
- Match detail and league detail use bundled sample data, not live data.
- The project has no automated tests.
- The Expo app name is still the template's ("StickerSmash").

## Author

Rodrigo Taciano: [LinkedIn](https://linkedin.com/in/rodrigo-taciano) · [GitHub](https://github.com/rodrigotaciano25)

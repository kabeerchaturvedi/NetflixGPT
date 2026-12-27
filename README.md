# NetflixGPT

Netflix-style movie browser built with React, Redux Toolkit and Firebase sign-in. Movies come from TMDB, and the GPT search page asks OpenAI for suggestions.

## Setup

The app lives in the `netflixgpt` folder and needs Node.js.

1. Install the dependencies and create your `.env` file:

   ```bash
   cd netflixgpt
   npm install
   cp .env.example .env
   ```

2. Fill in `.env`:

   | Variable | Where to get it |
   |---|---|
   | `REACT_APP_TMDB_TOKEN` | API Read Access Token in [TMDB settings](https://www.themoviedb.org/settings/api) |
   | `REACT_APP_FIREBASE_API_KEY` | Web API key in the [Firebase console](https://console.firebase.google.com/), under Project settings > General. The app does not load without it. |
   | `REACT_APP_OPENAI_KEY` | [OpenAI API keys](https://platform.openai.com/api-keys), used only by the GPT search |

   The rest of the Firebase configuration is in `src/utils/firebase.js`. To use your own Firebase project, replace those values too.

3. Start the app with `npm start` and open http://localhost:3000. Restart it whenever you change `.env`.

`npm run build` creates a production build in `netflixgpt/build`.

## Keeping the keys safe

- `.env` is ignored by Git. Only `.env.example`, which holds placeholders, is committed.
- Create React App puts `REACT_APP_*` values into the built JavaScript, so anyone who opens a deployed copy can read them. Do not deploy a build that contains a real OpenAI key: move those calls to a small server first.

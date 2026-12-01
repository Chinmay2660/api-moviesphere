# api-moviesphere

The backend for [MovieSphere](https://github.com/Chinmay2660/MovieSphere). A small Express service that sits between the app and [TMDB](https://www.themoviedb.org/), so your TMDB key never reaches the browser.

> This product uses the TMDB API but is not endorsed or certified by TMDB. It serves metadata only and does not host or stream films.

## ✨ Features

- **Secure TMDB proxy**: movies, series, search, trending, discover, genres, people and more, through one `/api` route.
- **Fast**: server-side caching and shared requests, so popular data is fetched once.
- **Reliable**: automatic retries on temporary network errors.
- **Protected**: rate limiting per IP, and only your allowed frontend origins can call it.
- **Easy to deploy**: runs locally or as a Vercel serverless function.

## 🚀 Installation

**Prerequisites:** Node.js 20 or later and a free [TMDB API key](https://www.themoviedb.org/settings/api).

```bash
git clone https://github.com/Chinmay2660/api-moviesphere.git
cd api-moviesphere
npm install
cp .env.example .env    # add your TMDB key
npm run dev
```

The API runs on `http://localhost:8000`. Check it with `http://localhost:8000/health`, then start the [frontend](https://github.com/Chinmay2660/MovieSphere).

### Configuration

Set these in `.env`:

| Variable | Required | Description |
| --- | --- | --- |
| `BASE_URL` | yes | TMDB base URL: `https://api.themoviedb.org/3` |
| `API_KEY` | yes | Your TMDB API key |
| `ACCESS_TOKEN` | no | TMDB read access token |
| `ALLOWED_ORIGINS` | no | Comma-separated frontend URLs allowed to call the API. Defaults to the live site and `localhost:5173`. |

## 🌐 Deployment

Deploy to Vercel and add the variables above in the project settings. In the frontend's `vercel.json`, point the `/api` rewrite at your deployment.

## 🧪 Tests

```bash
npm test
```

## 📄 License

ISC

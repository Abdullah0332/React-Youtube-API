# React-Youtube-API

A React app that searches YouTube through the YouTube Data API and plays the selected video in an embedded player.

## Features

- Search form that requests up to 10 results
- List of results with thumbnails and titles
- Embedded player with the title and description of the selected video
- Runs a default search when the page loads and selects the first result

## Built with

- React (Create React App, class and function components)
- Axios
- Semantic UI stylesheet, loaded from a CDN in `public/index.html`

## Project structure

- `src/apis/youtube.js`: Axios client for the YouTube Data API
- `src/components/App.js`: state and search request
- `src/components/Input.js`: search form
- `src/components/VideoList.js`, `VideoItems.js`: result list
- `src/components/VideoDetail.js`: player and details

## Getting started

1. Create an API key for the YouTube Data API v3 in the Google Cloud console.
2. Set it as the `KEY` constant in `src/apis/youtube.js`. The project does not read it from an environment variable.
3. Install and start:

```bash
npm install
npm start
```

The development server uses http://localhost:3000 by default.

## Status and limitations

- Learning project from 2020. It uses older library versions and may need an older Node.js release.
- The API key is part of the browser bundle, so it should be restricted by referrer and API in the Google Cloud console.
- There is no error handling for failed requests or for searches without results.

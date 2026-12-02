# Currency Calculator

A web application built with Vite and Tailwind CSS that calculates conversion values between various fiat currencies and cryptocurrencies using live exchange rate data.

## Features

- Dynamic dropdown population for source and target currencies from a defined currency mapping.
- Live exchange rate fetching from the `@fawazahmed0/currency-api` endpoint.
- Interactive form submission that calculates converted amounts and presents results via browser alerts.

## Requirements

- Node.js
- npm

## Installation

Install dependencies using npm:

```bash
npm install
```

## Usage

Start the local development server:

```bash
npm run dev
```

Build the application for production:

```bash
npm run build
```

Preview the production build locally:

```bash
npm run preview
```

## Project Structure

```
├── .gitignore
├── index.html
├── package-lock.json
├── package.json
├── srcipt.js
├── styles.css
└── vite.config.js
```

- `srcipt.js`: Populates currency selection options, handles form submit events, fetches conversion rates, and displays converted totals.
- `vite.config.js`: Configures Vite with the `@tailwindcss/vite` plugin.
- `index.html`: Entry point HTML structure.
- `styles.css`: Application stylesheet.

## External API

Exchange rates are fetched asynchronously from:

`https://cdn.jsdelivr.net/npm/@fawazahmed0/currency-api@latest/v1/currencies/{from_currency}.json`

## License

This project is licensed under the [ISC License](package.json).
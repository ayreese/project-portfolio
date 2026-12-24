# Project Portfolio

A single-page developer portfolio built with TypeScript, SCSS and Vite, without a UI framework.

## Features

- Projects loaded from Contentful, so they can be updated without a code change
- Skills carousel built on `a11y-slider`
- Contact form that submits through Formspree without leaving the page

## Run locally

```bash
git clone https://github.com/ayreese/project-portfolio.git
cd project-portfolio
npm install
```

Create a `.env.local` file with your Contentful details:

```
VITE_API_SPACEID=your_space_id
VITE_API_TOKEN=your_delivery_api_token
```

Then run `npm run dev`.

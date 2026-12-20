# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react/README.md) uses [Babel](https://babeljs.io/) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## Environment variables

Copy `.env.example` to `.env` and fill in your own values (`.env` is gitignored and must not be committed):

```
cp .env.example .env
```

- `VITE_APPWRITE_*` — your Appwrite endpoint, project, database, collection and bucket IDs.
- `VITE_TINYMCE_API_KEY` — your TinyMCE API key from the [Tiny dashboard](https://www.tiny.cloud/my-account/). Restrict the key to your domains in the dashboard's approved domains settings.

For deployments (e.g. Vercel/Netlify), set the same variables in the hosting provider's environment settings.

# currency-bot

Cloudflare Worker that scrapes a Telegram channel for FX rates and commits them to this repo.

The channel is not in the source — it comes from the `CHANNEL` secret.

## Deploy

```sh
npm install
npx wrangler login

# Put all secrets into .dev.vars (see .dev.vars.example) — gitignored,
# uploaded on every deploy.
npm run deploy
```

## Local

Put the same vars in `.dev.vars`.

```sh
npx wrangler dev

curl "http://localhost:8787/cdn-cgi/handler/scheduled"
```

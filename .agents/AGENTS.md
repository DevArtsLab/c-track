# Agent Guide

Cloudflare Workers port of career-tracker through vinext.

## Project context

- Foundation-aligned track for the career-tracker product; also deploys a Response Store Worker.

## Commands and safety

- `pnpm run dev`: vinext development server
- `pnpm run build`: Worker output
- `pnpm run deploy` plus `pnpm run deploy:response-store`: deploy both Workers
- Add `.cloudflare/types` to tsconfig include; run `cf workers types` before standalone typechecks.
- Run `pnpm approve-builds` then `pnpm install` if build scripts were blocked.

## Verification

- Full local check: `make check`

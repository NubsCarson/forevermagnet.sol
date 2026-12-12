# Forever Magnet

Permanent torrent and file archives on Solana via IQLabs IQ Code-In.

Forever Magnet lets anyone upload SHA-256 verified files to Solana, browse and recover archives without a wallet, and share `magnet:?` links (via the built-in BitTorrent Forever Seeder) or `.torrent` files backed by IQ Gateway web seeds even with 0 other peers.

## Links

- Live site: https://forevermagnet.sol.site/
- Mirror: https://forevermagnet.solanainternet.com/
- On-chain source (`iq-git`): https://git.iqlabs.dev/Axo6KLwdT9ecCMMT3DMQTh67xxoiGdpusJwZdVoGJGLW/forever-magnet
- Companion site (Weights): https://weights.sol.site/

## Development

Requires Node.js 20.19+ or 22.12+ (Node 24.x recommended).

```sh
npm install && npm test && npm run build
```

Useful scripts:

- `npm run dev` starts the local Vite dev server on `127.0.0.1`
- `npm test` runs the unit test suite (`tests/*.test.ts`)
- `npm run typecheck` checks both browser and worker TypeScript configs
- `npm run build` typechecks and builds the static bundle into `dist/`
- `npm run preview` serves the production `dist/` bundle locally

## CLI

The bundled CLI searches, verifies, downloads, and publishes archives from the terminal:

```sh
node --import tsx scripts/forever-magnet.ts --help
```

See [SKILL.md](SKILL.md) for the agent and CLI usage guide.

## Configuration

Public production defaults live in [.env.production](.env.production) (`VITE_FM_GENESIS_HASH`, `VITE_FM_RPC_URL`, `VITE_FM_GATEWAY_URL`, `VITE_FM_DONATION_ADDRESS`, `VITE_FM_SERVICE_FEE_RECIPIENT`, `VITE_FM_UPLOAD_FEE_ORIGIN`, `VITE_FM_WEIGHTS_URL`). Visitors can override RPC and gateway endpoints at runtime in Settings.

## License

MIT. See [LICENSE](LICENSE) and [NOTICE](NOTICE).

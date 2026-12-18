# Forever Magnet

> **Canonical repository:** [github.com/NubsCarson/forever-magnet](https://github.com/NubsCarson/forever-magnet) is the full monorepo (Rust codec, CLI, specs, release docs). This repo is a standalone mirror of its `forevermagnet/web` app, synced with each live release of https://forevermagnet.sol.site/. Open issues and pull requests on the canonical repository.

Permanent torrent and file archives on Solana via IQLabs IQ Code-In.

Publish files to Solana and recover them without a wallet. The browser verifies the original SHA-256 digest and torrent pieces. New uploads above 512 KiB use an indexed tree of verified chunks. A compatible IQ Gateway can serve the bytes directly to a torrent client.

Paste a public single-file BitTorrent v1 magnet or select a matching .torrent and file. The full file must be available before publication. The archive preserves the original infohash. Share the new link to add the gateway as a source. If a magnet is waiting for metadata, choose **Download .torrent** on the archive page. It includes the piece hashes and HTTP web seed.

The production build enables `VITE_FM_STREAMED_WEB_SEEDS=1`. V6 uses `/site/<archive>/payload.bin` and verifies the optional gateway .torrent before including its tracker. V7 media sessions use `/media/<source>`. Browser storage, gateway availability, metadata size and network fees still apply.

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

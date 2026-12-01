# LUMA Network

The LUMA Network marketing site and white paper. LUMA is an independent chain that uses the XRP Ledger protocol (Mainnet network ID 4242, Testnet 4243, native coin LUMA, addresses start with L).

- `index.html` is the whole website as one self-contained file. Open it in a browser or host it anywhere static. The white paper is built in as the **White paper** page.
- `whitepaper.html` is the interactive white paper on its own: 30 pages, a menu, arrow-key navigation and five calculators.
- `docs/LUMA-White-Paper.pdf` is the printable white paper.

## Run it locally

Open `index.html` in a browser, or serve the folder:

```
python3 -m http.server 8080
```

## Publish with GitHub Pages

A workflow in `.github/workflows/pages.yml` deploys the site on every push to `main`. One-time setup: in the repository go to **Settings → Pages** and set **Source** to **GitHub Actions**. The site will then be at `https://thecreator715.github.io/lumanetwork/`.

To use your own domain, add a `CNAME` file containing the domain name and point the DNS records at GitHub Pages.

## Notes

Figures and screens on the site are illustrations. Digital assets carry risk. Operator-run services (vaults, rewards, escrow, bridge) are custodial. Nothing here is investment advice.

Related: [Starsky wallet](https://github.com/thecreator715/starskywallet).

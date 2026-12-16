# Blockscout frontend configuration

The frontend reads its public settings from two files in [`server/`](../server/), mounted read-only into the container:

- `frontend-public.json`: used by the server side;
- `envs.js`: the same values for the browser (`window.__envs`).

They must contain exactly the same keys and values: `launch-frontend.cjs` refuses to start if they differ. Change both together, then recreate the `frontend` service.

Main settings: network name `Xitchain Testnet`, chain ID `101090`, currency XTC (18 decimals), testnet flag, API and app host `evm-explorer-testnet.xitchain.com`, stats service under `/stats-service`, MetaMask as wallet, no ads, no gas tracker.

Logo and icon: `NEXT_PUBLIC_NETWORK_LOGO` and `NEXT_PUBLIC_NETWORK_ICON` are set, and the frontend reads them from `/assets/configs/network_logo.svg` and `/assets/configs/network_icon.svg`; with `_dark` versions for the dark theme. The logo is the tile and wordmark of xitcoin.com (`server/network_logo.svg`, `server/network_logo_dark.svg`), the icon is the tile alone (`server/network_icon.svg`), and `server/favicon/` holds the browser icons. No source patch is applied for branding. Image-level fixes (icon sprite, missing module link) are listed in [`BLOCKSCOUT_IMAGE_PROVENANCE.md`](BLOCKSCOUT_IMAGE_PROVENANCE.md).

Colours: the Xitcoin palette of xitcoin.com, through three settings.

- `NEXT_PUBLIC_COLOR_THEME_OVERRIDES`: warm black `#100D0B` background, `#17130F` cards, orange `#F58804` / `#FFA033` for buttons and charts, the softer `#EDB06A` for links and tabs; the light theme uses the darker orange `#B45309` for text.
- `NEXT_PUBLIC_HOMEPAGE_HERO_BANNER_CONFIG`: warm black banner with a soft orange light, cream title, black search field (pale orange in the light theme).
- `NEXT_PUBLIC_COLOR_THEME_DEFAULT`: `dark`. This version of the interface follows the visitor's system on a first visit whatever this setting says, so nginx sets the dark theme once (cookies `chakra-ui-color-mode`, `chakra-ui-color-theme` and the marker `xt_theme`, HTML pages only); the visitor can then choose another theme in the settings menu.

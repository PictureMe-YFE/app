# Picture Me — web application

An early Picture Me web application for QR-based photo capture and sharing. A QR identifier leads into a guest flow; the code also contains account, dashboard, gallery and upload components.

This repository is part of the early [PictureMe-YFE project](https://github.com/PictureMe-YFE). Later Saudade applications are maintained separately in [thehnh-tech](https://github.com/thehnh-tech); this source should not be assumed to describe every later product version.

## Code map

- `app/(guest)/qr/[uuid]/` — QR entry and verification pages.
- `app/auth/` and `app/dashboard/` — account and dashboard routes.
- `components/TakePhoto.js`, `TakePhotoPermission.js` and `Gallery.jsx` — camera and photo interface components.
- `actions/` — authentication and QR-code operations.
- `app/api/uploadthing/` — upload integration.
- `models/` and `libs/` — persistence and service adapters.

## Development

```sh
npm install
npm run dev
```

The camera flow requires browser permission and a secure context supported by the browser, such as localhost for development. Configure the database, authentication and upload integrations required by the chosen workflow in local environment configuration. Do not use production accounts or personal photos for a public demonstration.

`npm run build`, `npm start` and `npm run lint` are defined in the manifest. The build also invokes the sitemap command. External service configuration and the guest flow need separate validation; a successful frontend build alone does not validate them.

## Starter attribution

This project was started from the [ShipFast JavaScript starter](https://shipfa.st/), by Marc Louvion. The product-specific application and content are maintained in this repository. See the [upstream documentation](https://shipfa.st/docs) for the starter's setup and conventions.

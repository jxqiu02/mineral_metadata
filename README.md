# Metadata Management

This is a full-stack project for geological and mineral sample metadata management. The frontend provides interfaces for metadata entry, QR code generation, and sample detail viewing. The backend provides MongoDB persistence, user identity forwarding, and a proxy layer for the Clowder API.

## Features

- Create and edit sample metadata
- Generate QR-code entry links from `sampleId`
- View recently saved samples
- Load previously saved samples from MongoDB
- Save metadata to both the local gateway database and Clowder
- Open sample detail pages directly through QR codes or URL parameters

## Tech Stack

### Frontend

- React 18
- TypeScript
- Vite 5
- Tailwind CSS 3
- Lucide React
- `bwip-js` 
- `nanoid`

### Backend

- Node.js 18
- Express 4
- Mongoose 8
- MongoDB
- `cors`
- `dotenv`

### Data and Integrations

- MongoDB for storing sample records and edited metadata
- Clowder API for reading and writing dataset/file metadata

## Project Structure

metadata/
├─ src/
│  ├─ App.tsx
│  ├─ DatasetPage.tsx
│  ├─ SamplePage.tsx
│  ├─ services/gatewayApi.ts
│  ├─ utils/qrEncoding.ts
│  └─ components/ui/
├─ server/
│  └─ index.js
├─ dist/
├─ package.json
├─ vite.config.ts
└─ README.md
```

## How It Works

### Frontend Routes

- `/`: main metadata entry page, rendered by `DatasetPage`
- `/?sid=<sampleId>`: sample detail page, rendered by `SamplePage`
- The frontend calls the backend through `/gateway/*`

### Backend Gateway

The backend exposes:

- `/gateway/me`: returns the current user
- `/gateway/samples`: create, update, and query sample records
- `/gateway/clowder/*`: proxy requests to the Clowder API

### Save Flow

1. The frontend builds a metadata payload from the form
2. It saves the payload to MongoDB through `/gateway/samples`
3. It writes the same metadata to Clowder through `/gateway/clowder/.../metadata`
4. After saving, the UI refreshes recent samples and can open the related Clowder page

## Requirements

- Node.js 18 or later
- npm 9 or later
- A reachable MongoDB instance
- A reachable Clowder service

## Install Dependencies

```bash
npm install
```

### Backend Environment Variables

Create a `.env` file in the project root:

```env
PORT=3001
MONGODB_URI=mongodb://127.0.0.1:27017/metadata
CLOWDER_BASE_URL=http://localhost:9000
AUTH_MODE=dev
```

Notes:

- `PORT`: backend gateway port, defaults to `3001`
- `MONGODB_URI`: required; the backend will not start without it
- `CLOWDER_BASE_URL`: base URL of the Clowder service; `/gateway/clowder/*` is proxied here
- `AUTH_MODE`:
  - `dev`: development mode, reads the user from the `x-dev-user` header and falls back to `dev@example.com`
  - `proxy`: production proxy mode, reads user info from `X-KVD-Payload`

### Frontend Environment Variables

Optional Vite variables:

```env
VITE_CLOWDER_PUBLIC_URL=http://localhost:9000
VITE_QR_BASE_URL=http://localhost:5173
```

Notes:

- `VITE_CLOWDER_PUBLIC_URL`: public Clowder base URL used when the frontend opens dataset/file pages
- `VITE_QR_BASE_URL`: base URL embedded into generated QR codes; 

## Local Development

During development, the frontend and backend need to run separately.

### 1. Start the backend

```bash
$env:MONGODB_URI="mongodb://127.0.0.1:27017/uq_metadata"
$env:CLOWDER_BASE_URL="http://localhost"
$env:AUTH_MODE="dev"
$env:PORT="3001"
npm run server
```

Default address:

```text
http://localhost:3001
```

### 2. Start the frontend

```bash
$env:VITE_QR_BASE_URL="http://localhost:5173"
npm run dev
```

Default address:

```text
http://localhost:5173
```



## Production Build

```bash
npm run build
```

Build output:

```text
dist/
```

After running, a .html, .css and .js file will be generated, which can be uploaded to UQcloud.



## Deployment

## Deployment Architecture

The production setup is to deploy two parts separately:

1. A static frontend
2. A Node.js gateway service

Typical setup:

- Deploy the frontend to Nginx or any static hosting platform
- Deploy the backend to a VM, Docker container or any Node.js-capable platform
- Use MongoDB locally
- Connect to an existing external Clowder deployment


##  Docker Deployment

- `frontend`: build `dist/` and serve it with Nginx
- `backend`: run `node server/index.js`

Connected to:

- MongoDB
- An external Clowder service

## Authentication Modes（under UQ network environment only）

### Development Mode

When `AUTH_MODE=dev`:

- The backend reads the user email from the `x-dev-user` header
- If the header is missing, it uses `dev@example.com`

This is intended for local development.

### Proxy Mode

When `AUTH_MODE=proxy`:

- The backend reads user data from the `X-KVD-Payload` header
- It supports either plain JSON
- It tries `email`, `preferred_username`, `upn`, and `user`

This is intended for integration behind an authenticated reverse proxy or identity gateway.

## Data Model

The main MongoDB sample record contains:

- `sampleId`
- `clowderType`: `dataset` or `file`
- `clowderId`
- `sampleUrl`
- `metadata`
- `createdBy`
- `updatedBy`
- `createdAt`
- `updatedAt`

`sampleId` is stored with a unique index.

## QR Code and Routing Rules

The QR encoding rules are defined in `src/utils/qrEncoding.ts`:

- version: `cmm-url-v3-query`
- route mode: `query`
- query key: `sid`

Example:

```text
https://frontend.example.com/?sid=S-20260222-ABC123
```

After scanning the QR code, the frontend resolves `sid` and opens the sample detail page.

## Available Scripts

Defined in `package.json`:

- `npm run dev`: start the Vite frontend dev server
- `npm run build`: run the TypeScript build and generate frontend static assets
- `npm run preview`: preview the frontend production build locally
- `npm run server`: start the Express gateway service

## API Overview

### Gateway Endpoints

- `GET /gateway/health`
- `GET /gateway/me`
- `POST /gateway/samples`
- `GET /gateway/samples`
- `GET /gateway/samples/:sampleId`
- `PUT /gateway/samples/:sampleId`

### Clowder Proxy Endpoints

- `GET /gateway/clowder/api/v2/datasets/:id/metadata`
- `POST /gateway/clowder/api/v2/datasets/:id/metadata`
- `PATCH /gateway/clowder/api/v2/datasets/:id/metadata`


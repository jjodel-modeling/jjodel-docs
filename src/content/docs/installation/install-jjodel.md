---
title: Install Jjodel Locally
description: Run Jjodel on your machine using Docker or building from source.
sidebar:
  order: 1
---

While Jjodel is designed as a cloud-native platform accessible at [app.jjodel.io](https://app.jjodel.io), you can also run it locally for offline use, development, or research purposes.

## Option 1: Docker (recommended)

Docker is the fastest way to run Jjodel locally.

### Prerequisites

- [Docker](https://docs.docker.com/get-docker/) installed on your machine. Docker Compose is not needed.

### Steps

1. Run the pre-built image:
   ```bash
   docker run --rm -p 3000:80 --name jjodel md2manoppello/jjodel-standalone:latest
   ```

2. Open your browser and go to `http://localhost:3000`.

3. To stop Jjodel, press `Ctrl+C` in the terminal. The container runs with `--rm`, so Docker removes it when it stops.

### Build the image yourself

If you want to build the image from the source instead of pulling it:

```bash
git clone https://github.com/jjodel-modeling/jjodel-frontend.git
cd jjodel-frontend
docker build -t jjodel:latest .
docker run --rm -p 3000:80 jjodel:latest
```

Then open `http://localhost:3000`.

### What's included

The image is the standalone Jjodel web application, served by nginx. It has no backend and no database.

On the sign-in page, choose **Offline mode** to work without an account. Jjodel then keeps your projects in the browser's local storage, so they belong to that browser and to that address (`http://localhost:3000`). The sign-in form itself still talks to the Jjodel cloud service. The **Offline mode** button appears only when you open the app through `localhost`.

## Option 2: Build from source

For developers who want to contribute to Jjodel or customize it.

### Prerequisites

- [Node.js](https://nodejs.org/) 22.12 or higher (the Docker build uses Node 22)
- [npm](https://www.npmjs.com/) 10 or higher (included with Node.js)
- [Git](https://git-scm.com/)

### Steps

1. Clone the repository. The application lives in its `frontend/` folder:
   ```bash
   git clone https://github.com/jjodel-modeling/jjodel-frontend.git
   cd jjodel-frontend/frontend
   ```

2. Install dependencies:
   ```bash
   npm i
   ```

3. Start the development server:
   ```bash
   npm start
   ```

4. Open your browser and go to `http://localhost:3000`.

### Production build

To build the application for production:

```bash
npm run build
```

The output goes to `frontend/dist/`.

### Development notes

- Jjodel uses **React 18 + TypeScript** with **Vite** as the bundler
- Styling is done with **SCSS**
- Icon library: **Bootstrap Icons** (the only permitted icon library)
- Code editor: **Monaco Editor**

For contribution details, see the README in the [jjodel-frontend repository](https://github.com/jjodel-modeling/jjodel-frontend) on GitHub.

:::caution[Local vs Cloud]
The local installation does not include cloud storage or real-time collaboration features. Projects you create in Offline mode are stored in your browser and are not accessible from [app.jjodel.io](https://app.jjodel.io).
:::

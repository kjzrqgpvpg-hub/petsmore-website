# PetsMore Website

A React-based pet supply store website that connects to the PetsMore backend API.

## Features

- Browse pet products from the backend API
- Add products to shopping cart
- Adjust quantities in cart
- Submit orders (pretend functionality)
- Responsive design

## Prerequisites

- Node.js (v18 or higher)
- The PetsMore backend running on https://localhost:8443

## Installation

```bash
npm install
```

## Running the Application

1. Make sure the PetsMore backend is running:
   ```bash
   cd ../petsmore
   ./petsmore
   ```

2. Start the development server:
   ```bash
   npm run dev
   ```

3. Open your browser to the URL shown in the terminal (typically http://localhost:5173)

## Building for Production

```bash
npm run build
```

The built files will be in the `dist` directory.

## API Configuration

The application connects to the backend API at `https://localhost:8443/products` through a proxy configured in `vite.config.js`. The proxy handles the HTTPS certificate issues during development.

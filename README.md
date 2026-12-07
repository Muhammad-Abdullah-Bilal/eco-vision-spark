# EcoVision AI (`eco-vision-spark`)

**EcoVision AI** is a web application for analyzing the environmental impact and sustainability of products from uploaded images. Built with React, TypeScript, Vite, Tailwind CSS, and shadcn/ui, it provides a drag-and-drop image upload workflow, visual eco-friendliness scoring, confidence indicators, and actionable sustainability suggestions.

---

## Features

- **Drag-and-Drop Image Upload** (`src/components/ImageUpload.tsx`): Supports clicking or dragging image files (`image/*`, recommended JPG/PNG/GIF up to 10 MB) with instant client-side preview, file removal, and upload/processing states.
- **Eco-Friendliness Analysis & Scoring** (`src/components/EcoResults.tsx`):
  - Displays an **Eco Score** (`0–100`) with color-coded thresholds (`>= 80` green, `>= 60` yellow, `< 60` red) and an animated progress bar.
  - Shows a product classification label and an **Eco-Friendly / Not Eco-Friendly** badge.
  - Renders an optional **Confidence** percentage bar (`0–100%`).
  - Highlights actionable **Suggestions** for sustainable alternatives and packaging improvements.
- **Error Handling & Toast Notifications** (`src/components/ErrorMessage.tsx`, `src/hooks/use-toast.ts`): Graceful error card with a **Try Again** retry action alongside Radix Toast and Sonner notifications.
- **Custom Eco Theme** (`src/index.css`, `tailwind.config.ts`, `src/components/ui/button.tsx`): Custom HSL eco palette, gradients (`gradient-eco`, `gradient-eco-subtle`, `gradient-hero`), shadows, and `eco` / `eco-outline` / `success` button variants.

> **Current Analysis Mode:** `src/pages/Index.tsx` currently uses a simulated 2-second mock response (returning a score between `60` and `100` and checking filenames for `plant` or `leaf`) while keeping the `axios` multipart request to `http://localhost:5000/predict` ready to enable. See [Backend API Integration](#backend-api-integration) below.

---

## Tech Stack

- **Framework & Language:** React 18, TypeScript 5
- **Build Tool:** Vite 5 (`@vitejs/plugin-react-swc`)
- **Styling & UI:** Tailwind CSS 3, shadcn/ui (Radix UI primitives), Lucide React icons, `tailwindcss-animate`
- **Routing & State:** `react-router-dom` v6, `@tanstack/react-query` v5
- **HTTP Client:** `axios`
- **Linting:** ESLint 9 with `typescript-eslint`, `eslint-plugin-react-hooks`, and `eslint-plugin-react-refresh`

---

## Project Structure

```text
eco-vision-spark/
├── public/
│   ├── favicon.ico
│   ├── placeholder.svg
│   └── robots.txt
├── src/
│   ├── assets/
│   │   └── eco-hero.jpg           # Hero background image
│   ├── components/
│   │   ├── ui/                    # shadcn/ui primitives & custom button variants
│   │   ├── EcoResults.tsx         # Score card, progress bars, badge, and suggestion UI
│   │   ├── ErrorMessage.tsx       # Error display card with retry button
│   │   └── ImageUpload.tsx        # Drag-and-drop & file picker image uploader
│   ├── hooks/
│   │   ├── use-mobile.tsx
│   │   └── use-toast.ts
│   ├── lib/
│   │   └── utils.ts               # Tailwind class merging helper (cn)
│   ├── pages/
│   │   ├── Index.tsx              # Main EcoVision AI landing & analysis page
│   │   └── NotFound.tsx           # 404 fallback route
│   ├── App.tsx                    # Providers (QueryClient, Tooltip, Toasters) & routes
│   ├── index.css                  # Tailwind directives & eco HSL theme variables
│   └── main.tsx                   # React root mount
├── index.html
├── package.json
├── tailwind.config.ts
├── tsconfig.json
└── vite.config.ts                 # Dev server on port 8080 & "@" alias to ./src
```

---

## Getting Started

### Prerequisites

- **Node.js** (v18+ recommended) and **npm** (or **Bun**, as `bun.lockb` is also included)

### Installation & Local Development

1. **Clone the repository:**
   ```sh
   git clone https://github.com/Muhammad-Abdullah-Bilal/eco-vision-spark.git
   cd eco-vision-spark
   ```

2. **Install dependencies:**
   ```sh
   npm install
   ```

3. **Start the development server:**
   ```sh
   npm run dev
   ```
   The app runs on `http://localhost:8080` (configured in `vite.config.ts`).

---

## Available Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Start the Vite development server on port `8080` |
| `npm run build` | Build the production bundle to `dist/` |
| `npm run build:dev` | Build in development mode (`vite build --mode development`) |
| `npm run lint` | Run ESLint across the repository |
| `npm run preview` | Preview the production build locally |

---

## Backend API Integration

In `src/pages/Index.tsx` (`handleSubmit`), the frontend prepares a `FormData` payload containing the uploaded file under the `image` field and includes a commented `axios.post` call targeting a Flask backend:

```ts
const response = await axios.post("http://localhost:5000/predict", formData, {
  headers: {
    "Content-Type": "multipart/form-data",
  },
});
```

To connect a live backend:
1. Run an inference server exposing `POST http://localhost:5000/predict` that accepts `multipart/form-data` with an `image` file field.
2. Return JSON matching the `EcoResult` interface (`src/pages/Index.tsx` & `src/components/EcoResults.tsx`):
   ```json
   {
     "label": "Eco-Friendly Item",
     "score": 88,
     "suggestion": "Consider reusable or minimal packaging.",
     "confidence": 0.92,
     "isEcoFriendly": true
   }
   ```
3. Uncomment the `axios.post` block in `src/pages/Index.tsx`, set `setResult(response.data)`, and remove the mock delay/response block.

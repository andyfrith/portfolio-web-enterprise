# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project Overview

This is a Next.js 16 portfolio web application using the App Router architecture, React 19, TypeScript, and Tailwind CSS v4. The project uses Bun as its package manager/runtime and follows Next.js best practices for modern web development.

## Development Commands

### Running the Application
```bash
bun dev              # Start development server on http://localhost:3000
bun run build        # Create production build
bun start            # Run production server
```

### Code Quality
```bash
bun run lint         # Run ESLint checks
```

### Testing
No test framework is currently configured in this project.

## Architecture

### Project Structure
- **App Router**: Uses Next.js App Router (`app/` directory) with file-based routing
- **Root Layout**: `app/layout.tsx` defines the HTML structure and includes Geist font configuration (sans and mono variants)
- **Pages**: Route pages are defined as `page.tsx` files within `app/` subdirectories
- **Static Assets**: Public files (SVGs, images) are stored in `public/` and referenced with `/filename`

### Styling
- **Tailwind CSS v4**: Uses the new `@tailwindcss/postcss` plugin architecture (not the traditional tailwind.config.js approach)
- **CSS Variables**: Custom theme variables defined in `app/globals.css` using `@theme inline` directive
- **Dark Mode**: Automatic dark mode support via `prefers-color-scheme` media query
- **Fonts**: Uses Next.js font optimization with Geist Sans and Geist Mono via `next/font/google`

### TypeScript Configuration
- **Path Aliases**: `@/*` maps to the root directory for cleaner imports
- **Strict Mode**: TypeScript strict mode is enabled
- **Target**: ES2017 with modern ESNext modules
- **Module Resolution**: Uses "bundler" strategy

### ESLint Configuration
- Uses Next.js recommended configs (`eslint-config-next/core-web-vitals` and `eslint-config-next/typescript`)
- Configured with the new flat config format (`eslint.config.mjs`)
- Ignores: `.next/`, `out/`, `build/`, and `next-env.d.ts`

## Key Patterns

### Component Creation
- Use React Server Components by default (no "use client" directive needed unless using client-side features)
- Place route components as `page.tsx` in appropriately named directories under `app/`
- Use TypeScript with proper type annotations

### Image Handling
- Always use `next/image` component for optimized images
- Specify `width`, `height`, and `alt` attributes
- Add `priority` for above-the-fold images

### Metadata
- Export `metadata` object from layout.tsx or page.tsx for SEO
- Type as `Metadata` from "next"

### Styling Conventions
- Use Tailwind utility classes directly in JSX
- Dark mode variants with `dark:` prefix
- Responsive breakpoints: `sm:`, `md:`, etc.
- CSS custom properties defined in `globals.css` for theme values

## Important Notes

- **Package Manager**: This project uses Bun (evidenced by `bun.lock`). Use `bun` commands instead of `npm` or `yarn`
- **Tailwind v4**: This uses the new Tailwind CSS v4 PostCSS plugin architecture, not the traditional config file approach. Configuration is done via CSS using `@theme` directive
- **Next.js 16**: Uses latest Next.js features including improved caching and App Router enhancements
- **React 19**: Uses the latest React version with enhanced client/server component handling

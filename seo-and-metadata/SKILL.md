---
name: seo-and-metadata
description: Implement technical SEO including canonical URLs, Open Graph, Twitter cards, JSON-LD structured data, and sitemaps.
triggers: [seo, open graph, metadata, json-ld, sitemap, robots.txt, canonical url]
aliases: [seo, opengraph]
allowed-tools: Read, Grep, Glob, Edit, Write, Bash
---

# Technical SEO & Structured Metadata

Ensure public web pages are cleanly crawlable, shareable, and accurately indexed.

## Implementation Checklist

1. **Core document metadata**:
   - Unique, descriptive `<title>` (50–60 chars) and `<meta name="description">` (120–160 chars) per indexable route.
   - Single `<link rel="canonical" href="https://...">` pointing to the authoritative URL (no query-param duplicates).
   - Valid `lang` attribute on `<html>` and responsive `<meta name="viewport">`.
2. **Social sharing previews**:
   - Populate `og:title`, `og:description`, `og:type`, `og:url`, and `og:image` (absolute HTTPS URL, 1200×630 recommended) plus `twitter:card` (`summary_large_image`).
3. **Structured data (JSON-LD)**:
   - Add `<script type="application/ld+json">` matching visible page content (`Organization`, `WebSite`, `Article`, `Product`, `BreadcrumbList`). Never include hidden/fabricated ratings or claims.
4. **Crawlability & performance**:
   - Serve accurate `robots.txt` and XML `sitemap.xml` (only canonical 200-status URLs; exclude auth/admin/error pages with `noindex`).
   - Protect Core Web Vitals: explicit image `width`/`height` (prevent CLS), preloaded hero/LCP assets, and semantic single `<h1>`.

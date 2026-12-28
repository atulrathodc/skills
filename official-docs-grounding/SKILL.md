---
name: official-docs-grounding
description: Ground framework and API implementations in authoritative official documentation URLs matched to the workspace's pinned dependency versions.
aliases: [official-docs, framework-docs]
triggers: [official documentation, check framework docs, latest api docs]
allowed-tools: web_fetch, web_search, Read
argument-hint: "<framework>"
---

# Official Framework Documentation Grounding

Before implementing non-trivial framework features or migrations:
1. **Check Pinned Version First**: Read `package.json`, `pom.xml`, `build.gradle`, `Cargo.toml`, `pyproject.toml`, or `go.mod` to confirm the exact major/minor version in use.
2. **Fetch Authoritative Docs Over Generic Blogs**: Prefer canonical upstream documentation (`docs.spring.io`, `react.dev`, `nextjs.org/docs`, `vuejs.org`, `angular.dev`, `expressjs.com`, `fastify.dev`, `docs.nestjs.com`, `fastapi.tiangolo.com`, `docs.djangoproject.com`, `flask.palletsprojects.com`, `pkg.go.dev`, `doc.rust-lang.org`, `quarkus.io/guides`, `micronaut.io/documentation`).
3. **Version-Delta Guard**: Verify that recommended APIs match the workspace's installed major version (e.g., Next.js App vs Pages Router, Spring Boot 2 `javax` vs 3 `jakarta`, React 18 vs 19, Three.js `<r152` vs `r152+`).

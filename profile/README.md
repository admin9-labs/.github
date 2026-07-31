# Admin9 Labs

Admin9 Labs builds SaaS products, full-stack application scaffolds, mobile foundations, identity infrastructure, and reusable Laravel extensions for modern teams.

## ADMIN9 SaaS Products

ADMIN9 is available in two product editions:

- **Single-tenant edition** for SaaS products that operate in one application workspace.
- **Multi-tenant edition** for SaaS products that require tenant workspaces, memberships, roles, and tenant-aware billing.

The product repositories are private. Visit [admin9.dev](https://admin9.dev) for product information and [docs.admin9.dev](https://docs.admin9.dev) for documentation.

## ADMIN9 Application Scaffold

An API-first, three-repository scaffold for separately developed and deployed application surfaces.

| Repository | Role | Primary stack |
| --- | --- | --- |
| [admin9-api-laravel](https://github.com/admin9-labs/admin9-api-laravel) | Backend for admin and member APIs, authentication, RBAC, audit logs, and OpenAPI contracts | Laravel, PHP |
| [admin9-web](https://github.com/admin9-labs/admin9-web) | Admin console with permission-aware navigation and API integration | Vue 3, TypeScript, Arco Design |
| [admin9-unibest](https://github.com/admin9-labs/admin9-unibest) | Member-facing H5 and WeChat Mini Program client | Vue 3, TypeScript, uni-app, Wot UI |

Both client repositories integrate with the API and OpenAPI contracts provided by `admin9-api-laravel`.

## Mobile Foundation

[admin9-app-flutter](https://github.com/admin9-labs/admin9-app-flutter) is a derivable Android/iOS Flutter App Foundation with the Admin9 Design System. It centralizes platform adaptation, accessibility, brand identity, and machine-enforced quality gates without claiming a connected backend or finished business app.

## Extensions

| Repository | Area | Purpose |
| --- | --- | --- |
| [laravel-oidc-client](https://github.com/admin9-labs/laravel-oidc-client) | Identity | OpenID Connect client for Laravel with Authorization Code Flow and PKCE |
| [laravel-oidc-server](https://github.com/admin9-labs/laravel-oidc-server) | Identity | OpenID Connect server capabilities for Laravel Passport |
| [blade-daisyui](https://github.com/admin9-labs/blade-daisyui) | UI | Reusable Blade components for DaisyUI 5 |
| [laravel-scramble-extensions](https://github.com/admin9-labs/laravel-scramble-extensions) | API documentation | Scramble support for Mitoop response, form-request, and query-builder conventions |

## Documentation

- [ADMIN9 website](https://admin9.dev)
- [ADMIN9 documentation](https://docs.admin9.dev)
- [Documentation source](https://github.com/admin9-labs/admin9-docs)

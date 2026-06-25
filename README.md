# Cloudflare Pages Redirects (ARCHIVED)

NOTE: This repo has been archived and is no longer maintained. We've migrated from middleware/_redirects files to a unified Cloudflare Worker called [Router](https://github.com/inds-space/Public_Router), which will help you manage redirects at the account level.

This DOES NOT mean that you can't use this, it just means that there's something ([Router](https://github.com/inds-space/Public_Router)) better to use than this. 

I did this due to 2 reasons:
1. We normally have so many redirects that we need to host that configuring it per-page will waste your time.
2. It's much more robust and simple to have ONE SINGLE WORKER do it all at the account level.

---

This repo is a simple guide to setting up redirects on Cloudflare Pages. It includes code examples and instructions you can copy directly into your project.

## Redirect Methods

There are two ways to handle redirects. Choose the one that fits your needs:

### 1. [Cloudflare Functions (Middleware)](./examples/V1/)
Best for complex rules, like redirecting all traffic from one domain to another while keeping the path the same. Uses a small JavaScript file.

### 2. [_redirects File](./examples/V2/)
The easiest way. Best for simple page-to-page redirects or basic wildcards. Uses a single text file.

## Why use this?

Redirects are useful for:
- Moving a site to a new domain.
- Catching traffic from the default `.pages.dev` address.
- Fixing broken links after a site update.

## License

Unlicense

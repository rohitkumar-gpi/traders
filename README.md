# SEO-Driven Home Services Marketplace Platform

## Project Overview
A full-stack marketplace connecting customers with local service providers like plumbers, electricians, and carpenters.

Primary goals:
- Generate organic traffic via SEO
- Convert visitors into bookings
- Support vendors, customers, and admin workflows
- Provide a CMS for SEO pages, blogs, and site settings

## Proposed Architecture
- Backend: Laravel (PHP) with MVC and API modules
- Frontend: Laravel Blade + Alpine.js / Tailwind CSS for SEO-friendly rendering
- Database: MySQL
- Deployment: local development first, then Hostinger shared hosting

## Core Modules
1. Authentication
   - Customer, Vendor, Admin login/signup
   - Email/password, password reset, RBAC
   - JWT/session support for API access

2. Marketplace
   - Service listing, categories, location filters
   - Booking workflow with status lifecycle
   - Vendor assignment logic
   - Razorpay integration + optional COD
   - Commission handling

3. CMS and SEO
   - Page builder with metadata, schema, FAQ
   - Blog system with SEO fields
   - Sitemap, robots.txt, clean URLs
   - Script injection and ads management

4. Admin
   - User/vendor/service management
   - CMS editing, menu builder, ads scheduler
   - Site settings, analytics scripts, redirects

## Initial Files
- `.gitignore` — standard Laravel / Node / OS ignores
- `README.md` — project summary and architecture
- `docs/architecture.md` — detailed module and schema plan
- `backend/README.md` — backend implementation notes
- `frontend/README.md` — frontend implementation notes
- `.env.example` — environment template

## Next Steps
1. Confirm backend technology (Laravel recommended)
2. Generate Laravel project in `backend/`
3. Implement database schema and auth
4. Build CMS pages + SEO features
5. Add booking/payment flows and admin panels

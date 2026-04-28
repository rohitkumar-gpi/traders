# Architecture & Database Plan

## Recommended Stack
- Backend: Laravel 11
- Frontend: Laravel Blade + Alpine.js + Tailwind CSS
- Database: MySQL
- Hosting: Hostinger shared hosting (PHP/MySQL)

## High-Level Modules

### Authentication
- Separate login/signup flows for Customer, Vendor, Admin
- Role-based access control (RBAC)
- Secure password reset via email
- Optional OTP login in future

### Marketplace
- Services, categories, location filters, service detail pages
- Booking workflow: Pending → Assigned → In Progress → Completed → Cancelled
- Vendor assignment by location, availability, rating
- Payments via Razorpay + optional COD
- Commission deduction and payment tracking

### CMS / SEO
- Admin page builder with meta fields and JSON-LD schema
- Blog posts with categories, tags, SEO metadata
- Auto-generated `sitemap.xml`
- Editable `robots.txt`
- Clean and SEO-friendly URLs
- Internal linking support in rich content

### Admin
- Menu builder with drag/drop ordering
- Header/footer/script injection
- Ads management with placement rules and scheduling
- Site settings and redirects management

## Core Database Tables

### Users / Vendors
- `users`
- `vendors`
- `roles`
- `permissions`

### Marketplace
- `services`
- `service_categories`
- `bookings`
- `payments`
- `reviews`

### CMS
- `pages`
- `blogs`
- `blog_categories`
- `tags`
- `menu_items`

### System
- `ads`
- `scripts`
- `settings`

## Important SEO Components
- `meta_title`, `meta_description`, `canonical_url`
- `slug` fields for pages, blogs, services
- `schema_json` or `structured_data`
- `faq` blocks for schema generation

## Edge Cases to Handle
- Double booking prevention
- Payment failure and rollback
- Vendor unavailability and reassignment
- Booking cancellations and refunds
- Duplicate SEO pages and canonicalization
- Broken URLs and redirect support

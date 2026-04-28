# Backend Plan

## Choice
Laravel is recommended for this project because it supports MySQL, shared hosting, server-side rendering, and rich CMS logic.

## Backend Responsibilities
- Authentication and RBAC
- Service and booking APIs
- CMS CRUD for pages and blogs
- Admin management for ads, scripts, menus, settings
- Payment integration with Razorpay
- Sitemap generation and SEO metadata

## Suggested Laravel Features
- Sanctum or JWT for API auth
- Policies and gates for role permissions
- Eloquent models for services, bookings, pages, blogs
- Artisan commands for sitemap and sitemap caching
- Queue handling for email, notifications, and payment webhooks

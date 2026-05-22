<p align="center">
  <img src="./docs/assets/banner.png" alt="DH Farms Banner" width="100%" />
</p>

<h3 align="center">
Premium Ratnagiri Alphonso mango ordering platform built for modern direct-to-customer commerce.
</h3>

<p align="center">
  <a href="https://dhfarms.vercel.app/">Live Demo</a> •
  <a href="#features">Features</a> •
  <a href="#architecture">Architecture</a> •
  <a href="#screenshots">Screenshots</a> •
  <a href="#tech-stack">Tech Stack</a>
</p>

<p align="center">

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express.js-Backend-black?logo=express)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?logo=supabase&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-06B6D4?logo=tailwindcss&logoColor=white)

</p>

---

# Live Demo

### Development Deployment

https://dhfarms.vercel.app/

DH Farms is currently deployed as a modern full-stack ecommerce platform using:
- React + Vite frontend
- Express backend
- Supabase database
- multilingual ordering workflows
- WhatsApp-assisted order confirmation system

---

# What is DH Farms?

DH Farms is a premium direct-to-customer mango commerce platform focused on delivering authentic Ratnagiri Alphonso mangoes through a modern digital ordering experience.

The platform combines:
- premium product presentation
- multilingual customer workflows
- operational order tracking
- WhatsApp-assisted ordering
- admin order management
- delivery-aware commerce workflows

into a lightweight commerce system designed for regional delivery operations.

Instead of behaving like a generic ecommerce template, DH Farms was built around the workflow of a real farm business:
- local deliveries
- customer trust
- operational simplicity
- branded ordering experience
- direct customer communication

The goal was to create a platform that feels:
> premium enough for customers, while remaining operationally practical for a real-world business.

---

# Why I Built This

Most small agricultural businesses still rely heavily on:
- manual WhatsApp ordering
- spreadsheets
- phone calls
- unstructured order tracking

This creates problems around:
- delivery coordination
- customer trust
- order verification
- operational visibility
- scaling seasonal demand

I wanted to build a system that modernizes direct farm sales while still preserving the simplicity and human interaction that local businesses depend on.

DH Farms started as an experiment around premium ecommerce UX and gradually evolved into a logistics-aware ordering platform with multilingual support, operational tooling, and structured order workflows.

---

# Features

## Premium Mango Storefront

DH Farms provides a curated ecommerce experience focused on premium Alphonso mango sales.

### Features
- premium product catalog
- curated product presentation
- seasonal product ordering
- responsive storefront
- modern mobile-first UI
- premium branding system

---

## Smart Cart & Checkout Workflow

The platform includes a complete customer ordering workflow.

### Features
- cart management
- quantity adjustment
- bulk order workflows
- server-side pricing validation
- structured checkout system
- delivery fee calculation

---

## Multilingual Ordering Experience

DH Farms supports multilingual customer interaction for regional accessibility.

### Supported Languages
- English
- Hindi
- Hinglish
- Marathi

### Features
- localized UI
- language persistence
- multilingual navigation
- multilingual checkout flow
- first-visit language selection

---

## Order Tracking System

Customers can track their orders using branded order IDs.

### Features
- branded tracking IDs
- order-status timeline
- delivery progress states
- tracking lookup workflow
- operational visibility

---

## WhatsApp Commerce Workflow

Instead of forcing complex account systems, DH Farms uses WhatsApp-assisted order confirmation workflows.

### Features
- automatic order summary generation
- formatted WhatsApp handoff
- customer order confirmation
- operational communication workflow
- lightweight commerce interaction

Generated order summary includes:
- order ID
- customer name
- delivery address
- contact number
- order total
- ordered items

---

## Admin Operations Panel

The platform includes operational tools for managing active orders.

### Features
- admin login system
- order management dashboard
- order search
- order status updates
- customer lookup
- operational tracking tools

---

# Architecture

## High-Level System Architecture

<p align="center">
  <img src="./docs/diagrams/System_Architecture.png" alt="System Architecture Diagram" width="100%" />
</p>

---

## Ecommerce Order Pipeline

<p align="center">
  <img src="./docs/diagrams/ecommerce_order_pipeline.png" alt="Ecommerce Order Pipeline Diagram" width="100%" />
</p>

---

## Admin Operations Workflow

<p align="center">
  <img src="./docs/diagrams/Admin_Operations_Workflow.png" alt="Admin Operations Workflow Diagram" width="100%" />
</p>

---

# How Ordering Works

```text
Customer Browses Products
            ↓
Adds Products To Cart
            ↓
Checkout & Delivery Selection
            ↓
Server-Side Pricing Validation
            ↓
Order Stored In Supabase
            ↓
Branded Order ID Generated
            ↓
WhatsApp Order Confirmation
            ↓
Customer Tracks Order Status
```

---

# Key Engineering Highlights

- Built a logistics-aware ecommerce workflow instead of a generic storefront
- Implemented server-authoritative pricing and delivery calculations
- Designed multilingual customer flows using lightweight localization architecture
- Built branded order ID generation and tracking workflows
- Developed operational admin tooling for real-world order management
- Implemented WhatsApp-assisted commerce flows for simplified customer interaction
- Built responsive mobile-first ecommerce UI optimized for regional users

---

# Tech Stack

## Frontend
- React 19
- TypeScript
- Vite
- Tailwind CSS
- Zustand
- Framer Motion
- React Router

---

## Backend
- Node.js
- Express.js
- Zod Validation
- REST APIs

---

## Database & Infrastructure
- Supabase
- PostgreSQL
- Vercel
- Cookie-based admin authentication

---

# Repository Structure

```bash
TheAlphonso/
│
├── api/
│   └── index.ts
│
├── src/
│   ├── components/
│   ├── pages/
│   ├── store/
│   ├── locales/
│   ├── lib/
│   ├── App.tsx
│   └── main.tsx
│
├── supabase/
│   └── migrations/
│
├── docs/
│   ├── assets/
│   ├── diagrams/
│   └── screenshots/
│
└── README.md
```

---

# Screenshots

## Homepage

<p align="center">
  <img src="./docs/screenshots/home.png" alt="Homepage Screenshot" width="100%" />
</p>

---

## Product Experience

<p align="center">
  <img src="./docs/screenshots/product.png" alt="Product Screenshot" width="100%" />
</p>

---

## Cart & Checkout

<p align="center">
  <img src="./docs/screenshots/cart.png" alt="Cart Screenshot" width="100%" />
</p>

---

## Admin Operations Panel

<p align="center">
  <img src="./docs/screenshots/admin.png" alt="Admin Screenshot" width="100%" />
</p>

---

# Delivery System

DH Farms uses a regional delivery model focused around:
- Panvel
- Kharghar
- Taloja
- Navi Mumbai
- Mumbai

The pricing engine dynamically calculates:
- delivery fees
- free-delivery eligibility
- regional operational costs

This makes the platform feel operationally realistic rather than using generic flat-rate ecommerce shipping.

---

# Multilingual System

The platform includes lightweight multilingual support using localized JSON-based translations.

### Current Languages
- English
- Hindi
- Hinglish
- Marathi

The system persists language selection locally and adapts the customer experience for regional accessibility.

---

# Engineering Challenges

## Server-Side Pricing Consistency

One of the biggest challenges was ensuring pricing calculations remained authoritative and tamper-resistant while still giving users real-time cart feedback.

This required:
- centralized pricing logic
- delivery-zone calculations
- consistent subtotal validation
- server-side total verification

---

## WhatsApp-Based Commerce Flow

Instead of forcing customers through complex ecommerce account systems, DH Farms uses a lightweight WhatsApp-assisted ordering workflow.

The challenge was creating:
- structured order formatting
- operationally useful order summaries
- branded confirmation workflows
- seamless customer handoff

while still maintaining a premium ecommerce experience.

---

## Responsive Ecommerce UX

The platform was designed mobile-first because most target customers are expected to use smartphones for ordering.

This required:
- responsive cart flows
- optimized checkout UX
- compact navigation systems
- multilingual layout handling

---

## Operational Order Management

The admin system needed to remain lightweight while still supporting:
- order tracking
- delivery updates
- customer lookup
- operational workflows

without turning the platform into an overly complex enterprise dashboard.

---

# Future Improvements

- payment gateway integration
- invoice/PDF generation
- inventory management
- automated delivery notifications
- analytics dashboard improvements
- real-time order updates
- customer accounts
- delivery partner workflows
- warehouse/inventory tooling

---

# Project Positioning

DH Farms is best positioned as:
- a premium direct-to-customer commerce platform
- a logistics-enabled ecommerce workflow system
- a regional delivery ordering platform
- a modern agricultural commerce product

The strongest aspect of the project is how it combines:
- premium ecommerce UX
- operational delivery logic
- multilingual workflows
- lightweight business tooling

into a system that feels practical for a real-world business instead of a generic ecommerce demo.

---

# Project Status

> Active Development

DH Farms continues evolving with ongoing improvements across:
- delivery workflows
- order operations
- multilingual UX
- mobile responsiveness
- commerce infrastructure

---

# Author

## Ehaan Dadarkar

- Portfolio: https://ed-port.vercel.app
- LinkedIn: https://linkedin.com/in/ehaan-dadarkar-1694a8351
- GitHub: https://github.com/Ehaan-Dadarkar
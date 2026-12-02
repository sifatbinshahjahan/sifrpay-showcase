# SifrPay

> **Zero-Fee Automated Mobile Banking Payment Verification Gateway** — Showcase & Architecture Overview

## Project Overview

**SifrPay** is a B2B payment automation platform tailored for Bangladeshi online merchants and SaaS businesses, enabling automated bKash, Nagad, and Rocket transaction (TrxID) verification without traditional percentage-based gateway fees.

## Problem Solved

Merchants in Bangladesh who accept personal or merchant mobile banking (bKash/Nagad/Rocket) often verify TrxIDs manually via screenshots or phone calls, causing order delays, human error, and lost sales. SifrPay automates TrxID matching and instant webhook/API confirmation.

## Key Features

- **Automated TrxID Verification**: Real-time matching of incoming mobile financial service (MFS) payment alerts against pending merchant invoices.
- **Merchant Dashboard**: Live transaction ledger, verification status tracking, and API key management.
- **Android Companion Integration**: Background listener architecture designed to sync verified payment notifications securely to the cloud API.
- **Multi-Channel Support**: Built for bKash, Nagad, and Rocket payment flows.

## Tech Stack

- **Frontend / API**: Next.js (App Router), React, TypeScript
- **UI & Components**: Tailwind CSS, Radix UI, Class Variance Authority, Lucide React
- **Database & Auth**: Supabase (PostgreSQL)
- **Hosting**: Vercel

## Live Demo

- **Live URL**: [https://sifr-pay.vercel.app](https://sifr-pay.vercel.app)

## Screenshots

> Add UI screenshots inside the `assets/` directory and link them below:

- `assets/merchant-dashboard.png` *(placeholder)*
- `assets/trxid-verification.png` *(placeholder)*

---

*Note: This is a code-free portfolio showcase repository. Source code is maintained privately.*

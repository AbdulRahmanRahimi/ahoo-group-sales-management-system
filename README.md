# Ahoo Group: Sales Management System

> **Client project** · Built by **Abdul Rahman Rahimi** ([Rahimi Tech Solution](https://github.com/AbdulRahmanRahimi)) · The source code is private to the client.

A sales management system for **Ahoo Group** in Afghanistan. It covers customer orders, customer accounts, payments received and payment promises, with WhatsApp messages in Pashto.

## Features

- **Dashboard**: money received and billed today, what customers owe, payment promises due, latest orders and highest balances, and money paid by customers for any period (this or last month, this or last year, all time)
- **Orders** with line items and discounts, billed straight to the customer's account, with printable bills
- **Customer accounts** with opening balances for debts from before the system, account statements, and search by name, phone number or its last 4 digits
- **Payments received** with printable receipts
- **Payment promises**: on the day a customer promised to pay, the system reminds staff with a sound, a pop-up and the notification bell, with a WhatsApp reminder button, until the amount is paid
- **WhatsApp click-to-send** messages in Pashto for "order booked", "order ready", "payment received" and balance reminders, from editable templates
- **Reports**: daily summary and customers who owe
- **Staff logins with roles** (owner, manager, counter/sales) and an activity log for the owner

## Engineering highlights

- **Balances are never stored.** They are calculated from opening balances, orders and payments, so they cannot drift.
- **Permissions are enforced in the database.** Row Level Security controls reads, and every write goes through a role-checked `SECURITY DEFINER` function.
- **Every save, edit and delete is logged** with the staff member's name, in plain words.
- **65 database tests** for balances, roles and permissions. They run inside a transaction that is rolled back, and only on a separate test database.
- **Business dates follow the Kabul calendar day**, and amounts are in Afghani (AFN).

## Tech stack

| Layer | Tools |
|---|---|
| Frontend | Next.js 16 (App Router), React 19, Tailwind CSS 4 |
| Backend | Supabase: PostgreSQL functions, Auth, Row Level Security |
| Hosting | Vercel |

---

Designed, built and deployed by **Abdul Rahman Rahimi**.

<h1 align="center">💍 Jewelry Store — E-commerce Platform</h1>

<p align="center">
  <strong>Shopping Cart · MoMo Payment · Loyalty Points · Admin Panel</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Laravel%209-FF2D20?style=for-the-badge&logo=laravel&logoColor=white"/>
  <img src="https://img.shields.io/badge/PHP%208-777BB4?style=for-the-badge&logo=php&logoColor=white"/>
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white"/>
</p>

---

## 📖 Overview

An online jewelry shop built with **Laravel**, covering the customer journey from browsing to payment, plus an admin back office.

### 🎯 What It Does

1. 🛍️ **Browses** categories and products
2. 🛒 **Orders** through cart and checkout
3. 💳 **Pays** with MoMo
4. 🎁 **Rewards** buyers with vouchers and loyalty points
5. 💬 **Supports** reviews, wishlist and support requests
6. 🔐 **Signs in** with email/OTP or social accounts

---

## 🏗️ System Architecture

```
┌───────────┐    ┌─────────────────────┐    ┌──────────┐
│  Blade UI │───▶│  Laravel 9          │───▶│  MySQL   │
└───────────┘    │  Controllers/Models │    └──────────┘
                 └──────────┬──────────┘
                            ▼
                 MoMo · Social login · Mail
```

---

## ✨ Key Features

### 🛒 Storefront
| Feature | Description |
|---------|-------------|
| **Cart & Checkout** | Orders with shipping zones |
| **Wishlist & Reviews** | Saved items and ratings |
| **Vouchers & Points** | Discounts and loyalty transactions |
| **Newsletter** | Email subscription |

### 🛠️ Admin
| Feature | Description |
|---------|-------------|
| **Catalogue** | Categories and products |
| **Orders** | Order management |
| **Content** | CMS pages |
| **Analytics** | Events and reports |
| **Accounts** | Roles, activation, login history |

---

## 🛠️ Tech Stack

| Component | Technology |
|-----------|-----------|
| **Framework** | Laravel 9 |
| **Auth** | Sanctum, Socialite |
| **Database** | MySQL |
| **Payment** | MoMo |

---

## 📂 Project Structure

```
app/Http/Controllers/   # Storefront and Admin controllers
app/Models/             # Eloquent models
database/migrations/    # Schema
resources/views/        # Blade templates
```

---

## ⚠️ Disclaimer

> This is a **showcase repository**. Source code is not included.  
> Built for learning and demonstration.

---

## 📄 License

All rights reserved.

---

<p align="center">
  <strong>Nguyễn Mạnh Dũng</strong>
  <br/>
  <a href="https://github.com/nguyendunghd69-hash">github.com/nguyendunghd69-hash</a>
</p>

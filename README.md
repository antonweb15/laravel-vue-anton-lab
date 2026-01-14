# Modern Real Estate Marketplace

A robust, full-stack real estate marketplace application built with **Laravel 11**, **Vue 3**, and **Inertia.js**. This project demonstrates a modern approach to building "monolithic" applications with a seamless Single Page Application (SPA) experience.

## 🚀 Tech Stack

-   **Backend:** Laravel 11 (PHP 8.2+)
-   **Frontend:** Vue 3 (Composition API)
-   **Bridge:** Inertia.js (Classic Monolith feel with SPA performance)
-   **Styling:** Tailwind CSS
-   **Build Tool:** Vite
-   **Database:** SQLite (for easy local setup) / Support for MariaDB/MySQL
-   **Other:** Ziggy (Routing), Headless UI, Axios

## ✨ Key Features

### 🏠 Listing Management
-   **Browse & Filter:** Search for listings with price and area filters.
-   **Realtor Dashboard:** Dedicated area for users to manage their own properties.
-   **CRUD Operations:** Create, edit, and delete listings.
-   **Image Gallery:** Upload and manage multiple images for each property using Laravel's storage system.
-   **Soft Deletes:** Ability to delete and restore listings.

### 💰 Offer System
-   **Make Offers:** Interested buyers can submit price offers for listings.
-   **Acceptance Workflow:** Property owners can view all offers and accept the best one, automatically marking the listing as sold.

### 🔔 Notifications
-   **Real-time Feel:** Users receive notifications when someone makes an offer on their listing.
-   **Read/Unread Status:** Manage notification history.

### 🔐 Authentication & Security
-   **Secure Auth:** Built-in registration, login, and logout.
-   **Email Verification:** Ensures user authenticity.
-   **Authorization:** Strict policy-based access control (only owners can edit/delete their listings).

## 🛠 Architectural Decisions

-   **Inertia.js:** Chosen to avoid the complexity of building a separate API. It allows using Vue components as views while keeping Laravel's powerful routing and controllers.
-   **Single-File Components:** Clean and modular frontend code using Vue's `<script setup>` syntax.
-   **Shared Data:** Efficiently sharing auth state and flash messages via Inertia middleware.
-   **Tailwind CSS:** For rapid UI development and a consistent, responsive design across all devices.
-   **Validation:** Robust server-side validation with immediate feedback on the frontend via Inertia's error handling.

## ⚙️ Installation

1.  **Clone the repository:**
    ```bash
    git clone <repository-url>
    cd master-laravel-vue-fullstack
    ```

2.  **Install PHP dependencies:**
    ```bash
    composer install
    ```

3.  **Install NPM dependencies:**
    ```bash
    npm install
    ```

4.  **Environment Setup:**
    ```bash
    cp .env.example .env
    php artisan key:generate
    ```

5.  **Database & Migrations:**
    ```bash
    touch database/database.sqlite
    php artisan migrate --seed
    ```

6.  **Run the application:**
    ```bash
    # Terminal 1: Vite dev server
    npm run dev

    # Terminal 2: Laravel server
    php artisan serve
    ```

## 📂 Project Structure

-   `app/Http/Controllers`: Backend logic for listings, offers, and auth.
-   `app/Models`: Database schemas and relationships (Listing, Offer, User).
-   `resources/js/Pages`: Vue components representing different pages.
-   `resources/js/Layouts`: Shared UI wrappers (navigation, footer).
-   `routes/web.php`: Application routing.

---
*Developed as a showcase of modern full-stack development skills.*

# E-Sign SaaS

A multi-tenant electronic signature and document management SaaS application built with **Laravel 10**, **Vue 3**, **Inertia.js**, and **Tailwind CSS v4**. Designed for seamless browser-based PDF viewing, interactive signature capture, automated PDF stamping, Stripe subscription billing, and production-grade OpenTelemetry observability.

---

## Key Features

- **Interactive Document Signing:** Client-side PDF rendering via `pdfjs-dist`, smooth canvas signature capture (`signature_pad`), QR code verification embedding, and server-side PDF stamping (`FPDI` / `TCPDF`).
- **SaaS Billing & Subscriptions:** Full-stack **Stripe** integration (`stripe/stripe-php` & `@stripe/stripe-js`) supporting checkout flows, webhook handling, and subscription lifecycle management.
- **Cloud Storage & Transactional Email:** Secure document storage on **AWS S3** (`league/flysystem-aws-s3-v3`) and automated notifications via **Resend**.
- **Modern Reactive UI:** Built with Vue 3, Inertia.js, Reka UI headless primitives, TanStack Table, and ApexCharts / Unovis analytics dashboards.
- **Production Observability:** End-to-end distributed tracing, metrics, and correlated logs powered by **OpenTelemetry** and **SigNoz**.
- **Automated CI/CD & Testing:** Unit and feature test suites for both PHP (`PHPUnit`) and JavaScript (`Vitest`), containerized with Docker and deployed via Jenkins CI to AWS EC2.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | PHP 8.3, Laravel 10, Laravel Sanctum, Laravel Breeze, Inertia.js |
| **Frontend** | Vue 3, Vite, Tailwind CSS v4, Reka UI, TanStack Table, Lucide Icons |
| **PDF & Signing** | `pdfjs-dist`, `signature_pad`, `setasign/fpdi`, `tecnickcom/tcpdf`, `qrcode` |
| **Payments & Storage** | Stripe (`stripe-php`, `@stripe/stripe-js`), AWS S3, Resend |
| **Observability** | OpenTelemetry PHP SDK & OTLP Exporter, SigNoz |
| **Testing & DevOps** | Vitest, Vue Test Utils, PHPUnit, Docker, Jenkins CI, AWS EC2 |

---

## Getting Started

### Prerequisites

- PHP `^8.3` & Composer
- Node.js `20+` & npm
- Docker & Docker Compose (optional, for containerized services)

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/fikriislamyy/esign-saas.git
   cd esign-saas
   ```

2. **Install PHP and JavaScript dependencies:**
   ```bash
   composer install
   npm install
   ```

3. **Configure environment variables:**
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```
   Update `.env` with your database, AWS S3, Stripe (`STRIPE_KEY`, `STRIPE_SECRET`, `STRIPE_WEBHOOK_SECRET`), and Resend credentials.

4. **Run database migrations:**
   ```bash
   php artisan migrate
   ```

5. **Start the development servers:**
   ```bash
   php artisan serve
   npm run dev
   ```

---

## Testing & Verification

Run the frontend unit test suite with Vitest:
```bash
npm test
```

Run the backend PHPUnit test suite inside the application container:
```bash
docker exec esign-app php artisan test
```

Run both suites together:
```bash
npm run test:all
```

---

## Operations & Runbooks

- **CI/CD & Deployment:** For Jenkins pipeline configuration and AWS EC2 deployment procedures, see [docs/deployment/jenkins-aws.md](docs/deployment/jenkins-aws.md).
- **Observability:** For local SigNoz traces, metrics, and correlated log setup, see [docs/observability.md](docs/observability.md).

---

## License

This project is open-sourced under the [MIT License](https://opensource.org/licenses/MIT).

# Valentino Lemor
### Desarrollador Full Stack & Backend · Python (FastAPI, Django, Flask) · Java (Spring Boot) · Angular · React

Estudiante avanzado (3.er año) de **Ingeniería en Sistemas de Información (UNLaR)** · La Rioja, Argentina *(Disponible en modalidad remota)*

- **Email laboral:** [valentinolemor.dev@gmail.com](mailto:valentinolemor.dev@gmail.com)
- **LinkedIn:** [linkedin.com/in/valentino-lemor-884665382](https://www.linkedin.com/in/valentino-lemor-884665382)
- **mi portfolio:** [https://valentino-lemor.pages.dev] (https://valentino-lemor.pages.dev)

---

## Sobre mí

Diseño y construyo plataformas web modulares y APIs RESTful seguras orientadas a producción, priorizando **arquitectura limpia, integridad transaccional en bases de datos SQL, seguridad de sesión/autorización y pruebas automatizadas**.

Trabajo principalmente en el ecosistema **Python** (`FastAPI`, `Django REST Framework`, `Flask`, `SQLAlchemy 2.0`, `Celery + Redis`) y **Java** (`Spring Boot`, `Spring Security`, `Hibernate/JPA`), integrando interfaces tipadas en **Angular 22**, **React 19**, **TypeScript** y **Astro**.

---

## Sistemas y Proyectos de Ingeniería

> **Nota sobre repositorios:** mis sistemas comerciales se mantienen en repositorios privados por licencia/comercialización, cada uno acompañado de su **video demo funcional**. El repositorio de mi **Portfolio Técnico** es público como muestra verificable de código, tests, seguridad y CI/CD.

| Proyecto | Stack principal | Arquitectura e ingeniería aplicada | Acceso / Demo |
| :--- | :--- | :--- | :--- |
| **Plataforma Gastronómica White-Label** | `FastAPI` · `React 18` · `SQLAlchemy 2.0` · `MySQL 8` · `Playwright` | Monolito Modular en 4 capas, KDS offline sin PII, ARCA (Ley 27.743), **Transactional Outbox (`SKIP LOCKED`)**, **2FA TOTP**, `76.72 KB gzip` y **678 tests** (`0` violaciones WCAG 2.2 AA). | Código privado · [Video demo](https://youtu.be/YB22bM94Aeo) |
| **PetShop Pro E-Commerce** | `Django 5.2 DRF` · `Angular 22 Zoneless` · `MySQL 8` · `Celery` · `Redis` | Checkout Zero-Trust (`/orders/quote/`), `Idempotency-Key`, `PAID_AFTER_CANCEL`, Patrón Strategy, JWT `HttpOnly` single-flight, **106 tests**, `-26.6%` CSS y CI con Gitleaks. | Código privado · [Video demo](https://youtu.be/e28yuaD7ZIE) |
| **Zona Fit — Gestión de Gimnasio** | `React 19` · `Vite 8` · `Tailwind 4` · `Django REST` · `MySQL 8.4` · `Docker` | Rediseño WCAG AA (`5.14:1`), `0` deps nuevas, `-85%` duplicación, kiosco DNI sin pérdida de foco, recibos imprimibles, locks `FOR UPDATE` y `0` warnings `oxlint`. | Código privado · [Video demo](https://youtu.be/KPAnPybcnh8) |
| **Portal Corporativo de RR.HH.** | `Angular 22 Zoneless` · `Flask 3.1` · `MySQL 8` · `Redis` · `Nginx` | Rediseño claro/oscuro bajo CSP `font-src 'self'`, Reactive Forms, focus trap, `WeakSet` dedup (`122.35 kB gzip`), JWT `token_version`, magic bytes, CSV anti-injection y `23` Vitest + Pytest. | Código privado · [Video demo](https://youtu.be/9Fx6UZZVb2Y) |
| **PetWMS — Gestión de Depósito** | `Django DRF` · `MySQL 8 InnoDB` · `React 19` · `Tailwind 4` | WMS 100% offline con **Kardex inmutable**, despacho **FEFO** estricto, locks `id ASC` anti-deadlock, Keyset pagination, CSV streaming, recall sanitario A4 y **59 tests sobre MySQL real**. | Código privado · [Video demo](https://youtu.be/PJ9KmEyIUHw) |
| **[Portfolio Técnico Bilingüe (ES/EN)](https://github.com/valelemor22-ai/portfolio)** | `Astro 7 SSG` · `TypeScript 6` · `CSS Nativo` · `GitHub Actions` | **0 KB de JS en cliente**, cabecera CSP estricta (`script-src 'none'`), **52 tests** (`node:test`) y Lighthouse CI `>= 95`. | **[Repo público](https://github.com/valelemor22-ai/portfolio)** |

---

## Stack Técnico

- **Backend Python:** Python 3.13, FastAPI, Django, Django REST Framework, Flask, SQLAlchemy 2.0, Marshmallow, Celery, Redis
- **Backend Java:** Java SE, Spring Boot, Spring Security, Spring MVC, Hibernate / JPA, Maven
- **Arquitectura & Seguridad:** Monolito Modular, REST APIs, OpenAPI 3.1, JWT, Sesiones opacas, 2FA TOTP, RBAC, Transactional Outbox, CSP
- **Frontend:** Angular 22 (Standalone, Zoneless Signals), React 19, Vite 8, TypeScript 6, JavaScript (ES6+), Astro, HTML5, CSS3, Tailwind CSS, WCAG 2.2 AA
- **Bases de Datos:** MySQL 8 (InnoDB), PostgreSQL, MariaDB, MongoDB (NoSQL), Alembic, modelado relacional y transacciones ACID
- **Infraestructura, QA & Herramientas:** Docker, Docker Compose, Nginx, Gunicorn, GitHub Actions (CI/CD), Pytest, Vitest, Playwright (`axe-core`), Postman, Lighthouse CI, Git

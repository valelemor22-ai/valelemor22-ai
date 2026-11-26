# Valentino Lemor
### Desarrollador Full Stack & Backend · Python (FastAPI, Django, Flask) · Java (Spring Boot) · Angular · React

Estudiante avanzado (3.er año) de **Ingeniería en Sistemas de Información (UNLaR)** · La Rioja, Argentina *(Disponible en modalidad remota)*

- **Email laboral:** [valentinolemor.dev@gmail.com](mailto:valentinolemor.dev@gmail.com)
- **LinkedIn:** [linkedin.com/in/valentino-lemor-884665382](https://www.linkedin.com/in/valentino-lemor-884665382)

---

## Sobre mí

Diseño y construyo plataformas web modulares y APIs RESTful seguras orientadas a producción, priorizando **arquitectura limpia, integridad transaccional en bases de datos SQL, seguridad de sesión/autorización y pruebas automatizadas**.

Trabajo principalmente en el ecosistema **Python** (`FastAPI`, `Django REST Framework`, `Flask`, `SQLAlchemy 2.0`, `Celery + Redis`) y **Java** (`Spring Boot`, `Spring Security`, `Hibernate/JPA`), integrando interfaces tipadas en **Angular 22**, **React 19**, **TypeScript** y **Astro**.

---

## Sistemas y Proyectos de Ingeniería

> **Nota sobre repositorios:** mis sistemas comerciales se mantienen en repositorios privados por licencia/comercialización. El repositorio de mi **Portfolio Técnico** es público como muestra verificable de código, tests, seguridad y CI/CD; ofrezco demostración funcional y revisión técnica guiada de los demás sistemas bajo solicitud.

| Proyecto | Stack principal | Arquitectura e ingeniería aplicada | Estado |
| :--- | :--- | :--- | :--- |
| **Plataforma Gastronómica White-Label** | `FastAPI` · `SQLAlchemy 2.0` · `MySQL 8` · `Jinja2 SSR` · `Playwright` | Monolito Modular en 4 capas, sesiones opacas, **2FA TOTP**, RBAC por sucursal, **Transactional Outbox (`SKIP LOCKED`)**, OpenAPI 3.1 y vistas WCAG 2.2 AA. | Código privado |
| **PetShop E-Commerce Corporativo** | `Django REST` · `Angular 22` · `MySQL 8` · `Celery` · `Redis` | Control atómico de concurrencia de stock e idempotencia, SimpleJWT con Blacklist, sanitización `nh3`, tareas asíncronas y CI con Gitleaks. | Código privado |
| **Zona Fit — Gestión de Gimnasio** | `Django 6.1 DRF` · `React 19` · `Tailwind 4` · `MySQL 8.4` · `Docker` | 4 roles JWT, check-in por DNI sin duplicados, auditoría contable de cobros, bajas lógicas y despliegue Gunicorn + Nginx. | Código privado |
| **Sistema RRHH Multi-Tenant PYME** | `Flask 3.1` · `SQLAlchemy 2.0` · `Angular 22 Signals` · `MySQL 8` | `Service Layer`, aislamiento `tenant_id`, SPA Angular Zoneless, auditoría de legajos/vencimientos, CSV/Excel y suite `Pytest`. | Código privado |
| **PetWMS — Gestión de Depósito** | `Python 3.13` · `Django` · `MySQL 8 InnoDB` · `JavaScript` · `Pytest` | **Kardex inmutable**, despacho estricto por lote **FEFO**, bloqueo transaccional de vencidos, **46/46 tests** y setup local 1-clic. | Código privado |
| **[Portfolio Técnico Bilingüe (ES/EN)](https://github.com/valelemor22-ai/portfolio)** | `Astro 7 SSG` · `TypeScript 6` · `CSS Nativo` · `GitHub Actions` | **0 KB de JS en cliente**, cabecera CSP estricta (`script-src 'none'`), **52 tests** (`node:test`) y Lighthouse CI >= 95. | **Repo público** |

---

## Stack Técnico

- **Backend Python:** Python 3.13, FastAPI, Django, Django REST Framework, Flask, SQLAlchemy 2.0, Marshmallow, Celery, Redis
- **Backend Java:** Java SE, Spring Boot, Spring Security, Spring MVC, Hibernate / JPA, Maven
- **Arquitectura & Seguridad:** Monolito Modular, REST APIs, OpenAPI 3.1, JWT, Sesiones opacas, 2FA TOTP, RBAC, Transactional Outbox, CSP
- **Frontend:** Angular 22 (Standalone, Zoneless Signals), React 19, TypeScript 6, JavaScript (ES6+), Astro, HTML5, CSS3, Tailwind CSS, WCAG 2.2 AA
- **Bases de Datos:** MySQL 8 (InnoDB), PostgreSQL, MariaDB, MongoDB (NoSQL), Alembic, modelado relacional y transacciones ACID
- **Infraestructura, QA & Herramientas:** Docker, Docker Compose, Nginx, Gunicorn, GitHub Actions (CI/CD), Pytest, Playwright (`axe-core`), Postman, Lighthouse CI, Git

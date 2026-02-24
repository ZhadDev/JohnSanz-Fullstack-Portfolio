# 🛡️ Fullstack Architecture & Audit Report: tsBuildReact + NodeBackend

![React 19](https://img.shields.io/badge/React-19-blue?logo=react)
![Node 24](https://img.shields.io/badge/Node.js-24-green?logo=node.js)
![TypeScript 5.9](https://img.shields.io/badge/TypeScript-5.9-blue?logo=typescript)
![Prisma 7](https://img.shields.io/badge/Prisma-7-2D3748?logo=prisma)
![AI Gemini](https://img.shields.io/badge/AI-Gemini-orange?logo=googlegemini)

## 📊 Resumen Ejecutivo
Este repositorio sirve como **Portal de Auditoría** para el ecosistema integrado por **tsBuildReact** (Frontend) y **NodeBackend** (API). No se trata de un proyecto estático, sino de un **motor de construcción de software dinámico** diseñado para aplicaciones de nivel empresarial (ERP/CRM).

La arquitectura destaca por su capacidad de **auto-generación de esquemas mediante IA**, seguridad criptográfica avanzada y una modularidad atómica que garantiza escalabilidad infinita.

---

## 🏗️ 1. Arquitectura del Sistema
El ecosistema implementa una separación de responsabilidades estricta bajo el patrón de **Módulos Atómicos**:

### **Frontend (tsBuildReact)**
* **Core:** React 19 + Vite 7 con TypeScript estricto.
* **UXLib:** Librería propietaria con más de **300 componentes** organizados semánticamente.
* **Theming:** Sistema de tokens RGB inyectables en CSS moderno, permitiendo transparencias dinámicas y personalización total sin dependencias pesadas.

### **Backend (NodeBackend)**
* **Runtime:** Node.js 24 (ESM nativo) + Express 4.22.
* **ORM:** Prisma 7.3 sobre PostgreSQL optimizado.
* **Schema Builder:** Motor dinámico que permite definir meta-entidades y relaciones N:M en tiempo real sin modificar el código fuente.

---

## 🔒 2. Seguridad y Resiliencia (Nivel Enterprise)
La seguridad es el pilar central de esta arquitectura:
* **Criptografía en Cliente:** Implementación de cifrado **AES-GCM (Web Crypto API)** en `storage.ts` para persistencia segura de datos sensibles.
* **Auth Flow:** Sistema de doble capa con **API Key (Header)** y **JWT (Bearer)** mediante Passport.js.
* **Protección Proactiva:** Configuración de Helmet, CORS restrictivo, Rate Limiting y sanitización estricta con **Joi** para mitigar riesgos de OWASP.

---

## 🤖 3. Innovación y Observabilidad
* **IA-Driven Development:** Integración nativa con **Google Gemini AI** para la generación automatizada de estructuras de datos y lógica de negocio.
* **Real-Time:** Comunicación bidireccional mediante **Socket.io** para actualizaciones de estado en vivo.
* **Monitoreo:** Sistema de logs robusto con **Winston** y exportación de métricas para **Prometheus** (`/metrics`).
* **Documentación Viva:** API documentada íntegramente con **Swagger UI** e historias de componentes en **Storybook**.

---

## 🛠️ Stack Tecnológico Consolidado

| Capa | Tecnologías Clave |
| :--- | :--- |
| **Frontend** | React 19, RTK Query, Redux Persist, Storybook, SCSS/CSS Modules. |
| **Backend** | Node 24, Prisma 7, PostgreSQL, Vitest, Joi, Winston. |
| **DevOps** | Docker, Docker Compose, Lefthook (Git Hooks), ESLint 10. |

---

## 🔐 Acceso al Código Fuente (Auditores & Reclutadores)
Por motivos de **propiedad intelectual y seguridad técnica** (debido a la implementación de protocolos criptográficos), el código fuente de estos repositorios es **privado**.

**Si eres un Reclutador Técnico, Tech Lead o CTO y deseas realizar una revisión profunda del código:**
1.  **Solicita acceso:** Envíame un mensaje directo por [LinkedIn] o abre un *Issue* en este repositorio.
2.  **Transparencia:** Estaré encantado de otorgar permisos de lectura (Read-only) temporales para evaluación profesional.

---
*Auditado y verificado por JohnSanz - Febrero 2026*

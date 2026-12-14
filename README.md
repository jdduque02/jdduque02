<div align="center">

# Jose David Duque Gutiérrez

**Desarrollador Senior Backend** · Arquitectura de Microservicios · Node.js & Python

Medellín, Colombia · Remote

[Portafolio](https://jdduque.site/) · [LinkedIn](https://linkedin.com/in/jose-david-duque-gutierrez-b504b51a1/) · [Email](mailto:jdduquegutierrez02@gmail.com)

![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat&logo=nestjs&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat&logo=rabbitmq&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![GCP](https://img.shields.io/badge/GCP-4285F4?style=flat&logo=googlecloud&logoColor=white)

</div>

---

## Sobre mí

Más de 6 años diseñando e implementando arquitecturas de microservicios escalables. Trabajo principalmente con **NestJS**, **FastAPI** y arquitectura **Hexagonal**, con foco en Clean Code, SOLID y DRY.

Mi especialidad son los **servicios asíncronos**: cargas masivas de datos, procesamiento de archivos con colas de trabajo, eventos y reintentos automáticos. Sistemas que se mantienen correctos y observables bajo carga real, no solo en el happy path.

Actualmente lidero la modernización de sistemas y la mentoría técnica de equipos bajo metodologías ágiles, con pipelines CI/CD en Jenkins y despliegue en GCP/AWS.

## Trayectoria

| Rol | Organización | Periodo |
| --- | --- | --- |
| Desarrollador Senior Backend | Domina SAS | Abr 2025 – actualidad |
| Desarrollador Full Stack | DI – Data Innovations S.A.S | May 2022 – Abr 2025 |
| Desarrollador Web | DATA IN SITU S.A.S | Feb 2020 – Abr 2022 |
| Analista de Datos | Pintuco S.A.S | Jul 2019 – Ene 2020 |

Algunos proyectos: modernización de sistemas legacy a microservicios, plataformas financieras multi-tenant y un sistema de prenómina colombiana. Detalle en el [portafolio](https://jdduque.site/).

## Ahora mismo

- Construyendo **Cost Manager**, un sistema de gestión financiera personal end-to-end con arquitectura hexagonal.
- Profundizando en Kubernetes y arquitectura orientada a eventos.
- Abierto a colaborar en proyectos open source de backend en Node.js o Python.

---

## Proyecto destacado: Cost Manager

Sistema de gestión financiera personal end-to-end en 4 capas (Controller → Service → Repository → Entity), con el dominio aislado de la infraestructura y pensado para escalar como microservicios.

| Componente | Descripción | Stack |
| --- | --- | --- |
| API *(privado)* | API multi-módulo: auth con Keycloak, cache Redis, mensajería RabbitMQ, procesamiento asíncrono, notificaciones WebSocket, i18n y auditoría. Documentada con Swagger, cubierta con Jest y SonarQube. | NestJS 11 · PostgreSQL/TypeORM · Redis · RabbitMQ · Keycloak |
| Web *(privado)* | Panel de costos, transacciones y objetivos financieros, sincronizado en tiempo real vía Socket.io. | React 19 · TanStack Query/Start · Tailwind · shadcn/ui |
| [App móvil](https://github.com/jdduque02/cost-manager-app-movil) | App móvil para gestionar costos desde cualquier lugar. | React Native · Expo · Zustand · TanStack Query |

**Servicios asíncronos**: el flujo detrás de las cargas masivas y el procesamiento de archivos.

```
Cliente / Scheduler → Cola (RabbitMQ / Redis) → Worker → Persistencia → Notificación
    Sube CSV/XLSX         Encola el trabajo         Procesa     DB      WebSocket / Email
```

Con reintentos automáticos, dead-letter queues para trazabilidad y estado por job: `pendiente → procesando → completado / fallido`.

---

## Stack principal

**Backend**: NestJS 11 · Node.js · TypeScript · FastAPI · Python · Express.js · Socket.io · JWT · Swagger

**Datos y mensajería**: PostgreSQL · TypeORM · Redis · MongoDB · MySQL · Keycloak · RabbitMQ

**DevOps y cloud**: Docker · Jenkins · GCP · AWS · Kubernetes · SonarQube · Jest

**Frontend**: React · TanStack Query · Tailwind CSS · Vite · Expo · React Native · Vue.js

**Cómo trabajo**: GitFlow (`main` / `develop` / `feature/*` / `release/*` / `hotfix/*`) con Conventional Commits (`feat(scope): ...`), revisión por PR y CI antes de mergear.

---

<div align="center">

![Stats](https://github-readme-stats.vercel.app/api?username=jdduque02&theme=tokyonight&hide_border=true&include_all_commits=true)
![Top Langs](https://github-readme-stats.vercel.app/api/top-langs/?username=jdduque02&theme=tokyonight&hide_border=true&layout=compact)

¿Proyecto, idea o quieres hablar de backend y arquitectura? [Escríbeme](mailto:jdduquegutierrez02@gmail.com) o conecta en [LinkedIn](https://linkedin.com/in/jose-david-duque-gutierrez-b504b51a1/).

</div>

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=180&color=0:0f172a,100:2563eb&text=Jose%20David%20Duque&fontColor=ffffff&fontSize=44&fontAlignY=38&desc=Senior%20Backend%20Developer&descSize=18&descAlignY=60" alt="Jose David Duque - Senior Backend Developer" width="100%" />

**Microservicios · Servicios asíncronos · Node.js & Python**

📍 Medellín, Colombia · 🌎 Remoto

<a href="https://jdduque.site/"><img src="https://img.shields.io/badge/Portafolio-0f172a?style=for-the-badge&logo=astro&logoColor=white" alt="Portafolio" /></a>
<a href="https://linkedin.com/in/jose-david-duque-gutierrez-b504b51a1/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="mailto:jdduquegutierrez02@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>

</div>

<br />

## 👋 Sobre mí

Más de **6 años** diseñando e implementando arquitecturas de microservicios escalables con **NestJS**, **FastAPI** y arquitectura **Hexagonal**, con foco en Clean Code, SOLID y DRY.

Mi especialidad son los **servicios asíncronos**: cargas masivas de datos, procesamiento de archivos con colas de trabajo, eventos y reintentos automáticos. Sistemas que se mantienen correctos y observables bajo carga real, no solo en el happy path.

Hoy lidero la modernización de sistemas y la mentoría técnica de equipos con metodologías ágiles, CI/CD en Jenkins y despliegue en GCP/AWS.

<br />

## 🔭 Ahora mismo

|  |  |
| :-- | :-- |
| 🔨 **Construyendo** | **Cost Manager**, gestión financiera personal end-to-end con arquitectura hexagonal |
| 📚 **Aprendiendo** | Kubernetes y arquitectura orientada a eventos |
| 🤝 **Abierto a** | Colaborar en proyectos open source de backend en Node.js o Python |

<br />

## 🚀 Proyecto destacado: Cost Manager

Sistema de gestión financiera personal en 4 capas, con el dominio aislado de la infraestructura y pensado para escalar como microservicios.

<div align="center">

```mermaid
flowchart LR
    A[Controller<br/>HTTP] --> B[Service<br/>reglas de negocio] --> C[Repository<br/>persistencia] --> D[(Entity<br/>modelo)]
```

</div>

| Componente | Qué hace | Stack |
| :-- | :-- | :-- |
| 🔒 **API** *(privado)* | Auth con Keycloak, cache Redis, mensajería RabbitMQ, procesamiento asíncrono, notificaciones WebSocket, i18n y auditoría. Swagger, Jest y SonarQube. | `NestJS 11` `PostgreSQL` `Redis` `RabbitMQ` `Keycloak` |
| 🔒 **Web** *(privado)* | Panel de costos, transacciones y objetivos, sincronizado en tiempo real vía Socket.io. | `React 19` `TanStack` `Tailwind` `shadcn/ui` |
| 📱 [**App móvil**](https://github.com/jdduque02/cost-manager-app-movil) | Gestión de costos desde cualquier lugar. | `React Native` `Expo` `Zustand` `TanStack Query` |

<details>
<summary><b>⚙️ Cómo funcionan las cargas masivas (servicios asíncronos)</b></summary>

<br />

```mermaid
flowchart LR
    A[Cliente / Scheduler<br/>sube CSV o XLSX] --> B[Cola<br/>RabbitMQ / Redis] --> C[Worker<br/>procesa] --> D[(Base de datos)] --> E[Notificación<br/>WebSocket / Email]
    C -. reintentos .-> B
    B -. fallo definitivo .-> F[Dead-letter queue]
```

Cada job pasa por `pendiente → procesando → completado / fallido`, con reintentos automáticos y dead-letter queues para trazabilidad.

</details>

<br />

## 🧰 Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=nestjs,nodejs,ts,python,fastapi,express,postgres,mongodb,mysql,redis,rabbitmq,docker,kubernetes,gcp,aws,jenkins,react,vite,tailwind,vue&perline=10" alt="Stack tecnológico" />

</div>

| | |
| :-- | :-- |
| **Backend** | NestJS 11 · Node.js · TypeScript · FastAPI · Python · Express · Socket.io · JWT · Swagger |
| **Datos y mensajería** | PostgreSQL · TypeORM · Redis · MongoDB · MySQL · Keycloak · RabbitMQ |
| **DevOps y cloud** | Docker · Jenkins · GCP · AWS · Kubernetes · SonarQube · Jest |
| **Frontend** | React · TanStack Query · Tailwind CSS · Vite · Expo · React Native · Vue.js |

<br />

## 🧭 Trayectoria

| Periodo | Rol | Organización |
| :-- | :-- | :-- |
| **Abr 2025 – hoy** | Desarrollador Senior Backend | Domina SAS |
| May 2022 – Abr 2025 | Desarrollador Full Stack | DI – Data Innovations S.A.S |
| Feb 2020 – Abr 2022 | Desarrollador Web | DATA IN SITU S.A.S |
| Jul 2019 – Ene 2020 | Analista de Datos | Pintuco S.A.S |

Proyectos destacados: modernización de sistemas legacy a microservicios, plataformas financieras multi-tenant y un sistema de prenómina colombiana. Detalle en el [portafolio](https://jdduque.site/).

<br />

## 🔀 Cómo trabajo

GitFlow (`main` · `develop` · `feature/*` · `release/*` · `hotfix/*`) con Conventional Commits (`feat(scope): descripción`), revisión por PR y CI antes de mergear.

<br />

## 📊 GitHub

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=jdduque02&theme=tokyonight&hide_border=true&include_all_commits=true&show_icons=true" />
  <img src="https://github-readme-stats.vercel.app/api?username=jdduque02&theme=default&hide_border=true&include_all_commits=true&show_icons=true" alt="Estadísticas de GitHub" height="165" />
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=jdduque02&theme=tokyonight&hide_border=true&layout=compact" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=jdduque02&theme=default&hide_border=true&layout=compact" alt="Lenguajes más usados" height="165" />
</picture>

<br /><br />

¿Un proyecto, una idea o charlar de backend y arquitectura?<br />
**[Escríbeme](mailto:jdduquegutierrez02@gmail.com)** o conecta en **[LinkedIn](https://linkedin.com/in/jose-david-duque-gutierrez-b504b51a1/)**

<img src="https://capsule-render.vercel.app/api?type=waving&height=90&color=0:0f172a,100:2563eb&section=footer" alt="" width="100%" />

</div>

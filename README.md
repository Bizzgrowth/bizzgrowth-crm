<div align="center">

# Bizzgrowth CRM

**CRM de código abierto para cualquier negocio, con un agente de IA que atiende por WhatsApp, Instagram y Facebook.**

Lleva tus leads de la primera pregunta a la venta, agenda sin choques, cobra y haz campañas.
Deja que la IA atienda a cada cliente en segundos y le pase a tu equipo lo que necesita una persona.

![Node 24](https://img.shields.io/badge/Node-24-339933?logo=node.js&logoColor=white)
![Angular 22](https://img.shields.io/badge/Angular-22-DD0031?logo=angular&logoColor=white)
![NestJS 10](https://img.shields.io/badge/NestJS-10-E0234E?logo=nestjs&logoColor=white)
![PostgreSQL 16](https://img.shields.io/badge/PostgreSQL-16%20%2B%20pgvector-4169E1?logo=postgresql&logoColor=white)
![Chatwoot](https://img.shields.io/badge/Chatwoot-bandeja-1F93FF)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![Licencia MIT](https://img.shields.io/badge/licencia-MIT-green)

[Instalación rápida](#instalación-rápida) · [Despliegue](#despliegue-en-tu-servidor) · [Documentación](docs/README.md) · [Personalizar](docs/personalizar.md)

</div>

---

## Qué es

Bizzgrowth CRM reúne en un solo sistema lo que un negocio necesita para vender por chat:

- un **panel de gestión** para leads, pipeline, clientes, agenda, cobros, campañas, promociones, inventario,
  documentos y el equipo con sus permisos;
- un **agente de IA** que atiende por WhatsApp (texto, audios y fotos). Resuelve dudas con lo que tú le enseñas, aparta
  citas, reconoce comprobantes de pago y pasa la conversación a una persona cuando hace falta;
- una **bandeja de equipo en Chatwoot**, donde tus asesores atienden lo que la IA les pasa, con pestañas del CRM
  dentro de cada conversación.

No está casado con ningún sector. Sirve para una inmobiliaria, una academia, una tienda, una agencia o servicios
profesionales. Tú defines tus servicios, tus etapas de venta y cómo habla la IA, todo desde el panel y sin tocar
código. Es multinegocio: varias cuentas en una misma instalación, cada una ve solo lo suyo.

## Capturas

| Inicio | Pipeline |
|---|---|
| ![Tablero de inicio](docs/assets/readme/inicio.webp) | ![Pipeline por etapas](docs/assets/readme/pipeline.webp) |
| **Agenda** | **Leads** |
| ![Agenda de citas](docs/assets/readme/agenda.webp) | ![Lista de leads](docs/assets/readme/leads.webp) |
| **Asistente de IA configurable** | **Servicios** |
| ![Módulo de inteligencia artificial](docs/assets/readme/ia.webp) | ![Catálogo de servicios](docs/assets/readme/servicios.webp) |

<sub>Datos ficticios de `node scripts/datos-demo.mjs`.</sub>

## Funciones principales

| | |
|---|---|
| **Leads y pipeline** | Tablero por etapas con pipelines, etapas y automatizaciones configurables; temperatura y puntaje de cada lead, tiempos de respuesta (SLA) y avisos al equipo. |
| **Clientes y agenda** | Ficha del cliente, citas sin choques por profesional, confirmaciones, recordatorios, lista de espera y lo que agenda la IA, para que tu equipo lo confirme. |
| **Agente de IA** | Entiende texto, audios y fotos; responde con tu catálogo y tus precios; aparta citas; lee comprobantes de pago y pasa a una persona por temas sensibles, reclamos o cuando el cliente lo pide. |
| **IA configurable sin programar** | Comportamiento, tono, mensajes fijos, protocolos, conocimiento del negocio, preguntas sin respuesta, área de pruebas e historial de versiones; los cambios aplican al instante. |
| **IA con el proveedor que elijas** | DeepSeek, Anthropic, OpenAI o Gemini a través de LiteLLM, con el saldo de cada proveedor a la vista. |
| **WhatsApp, Instagram y Facebook** | WhatsApp por **código QR** (Evolution API incluido) o por la **API oficial de Meta**, más Instagram y Messenger, todo en la bandeja de Chatwoot. |
| **Ventas y cobros** | Cotizaciones y órdenes, pagos con Mercado Pago, promociones con código y vigencia. |
| **Campañas** | Segmentos, plantillas de WhatsApp aprobadas por Meta, envío y métricas, con bajas respetadas. |
| **Anuncios** | Atribución de anuncios y envío de conversiones a Meta (CAPI) y a Google Ads. |
| **Voz** | Notas de voz con ElevenLabs, si lo enciendes. |
| **Negocio** | Servicios y catálogo de precios, inventario con bodegas y lotes, documentos con vencimientos y alarmas. |
| **Seguridad** | Permisos por rol, verificación en dos pasos, auditoría, datos personales cifrados en la base y exportación de datos. |

## Arquitectura

```mermaid
flowchart LR
  cliente["Cliente<br/>WhatsApp · Instagram · Messenger"] --> canal["Canal<br/>Evolution API (QR) · Meta Cloud API"]
  canal --> chatwoot["Chatwoot<br/>bandeja del equipo"]
  equipo["Equipo"] --> chatwoot
  equipo --> panel["Panel del CRM<br/>Angular"]
  chatwoot -- "agent bot · webhooks" --> agente["Agente de IA<br/>NestJS"]
  agente --> llm["LiteLLM"] --> modelos["DeepSeek · Anthropic ·<br/>OpenAI · Gemini"]
  agente -- "API interna con token" --> api["API del CRM<br/>NestJS + trabajos"]
  panel --> api
  chatwoot -- "pestañas del CRM" --> panel
  api --> db[("PostgreSQL<br/>datos cifrados")]
  api --> redis[("Redis<br/>colas")]
```

El CRM es la fuente de verdad: negocios, usuarios, permisos, pipeline, agenda y la configuración de la IA. La IA no
toca la base de datos: consulta y escribe en el CRM por una API interna, que valida cada operación.

**Stack:** Angular 22 + Angular Material · Node 24 + NestJS 10 + BullMQ · PostgreSQL 16 + pgvector · Redis 7.2 ·
LiteLLM · Chatwoot · Evolution API · Caddy · Docker Compose.

## Instalación rápida

Requisitos: Docker con Compose v2 y `openssl`.

```bash
git clone https://github.com/Bizzgrowth/bizzgrowth-crm.git
cd bizzgrowth-crm
./instalar.sh --completo           # CRM + agente de IA + Chatwoot + Evolution (WhatsApp por QR)
node scripts/datos-demo.mjs        # opcional: datos de ejemplo para recorrer el panel
```

Otras formas: `./instalar.sh` levanta solo el CRM, y `./instalar.sh --completo --simulador` agrega un simulador de
la API de Meta para probar WhatsApp sin enviar mensajes reales.

`instalar.sh` crea el `.env` con claves al azar, busca puertos libres, construye las imágenes, levanta todo y deja
Chatwoot conectado al CRM y al agente. La primera vez tarda varios minutos. Se puede volver a correr sin perder nada.
Al terminar muestra todas las direcciones y dónde están las contraseñas.

| Servicio | Dirección por defecto |
|---|---|
| Panel del CRM | http://localhost:3000 |
| API (salud) | http://localhost:4000/api/salud |
| Chatwoot | http://localhost:3010 |
| Evolution API | http://localhost:8080 |
| Agente de IA | http://localhost:4100 |
| Simulador de Meta | http://localhost:4301 |

Todo se publica solo en `127.0.0.1`. Si un puerto estaba ocupado, el instalador usa el siguiente libre y lo anota en
`.env` (`PANEL_PUERTO`, `API_PUERTO`, `CHATWOOT_PUERTO`...).

**Usuarios de prueba.** El primer arranque crea un negocio de ejemplo con `owner@crm.local` (Dirección),
`admin@crm.local` (Administración), `asesora@crm.local` (Asesor) y `profesional@crm.local` (Profesional). Sus
contraseñas están en `.env` (`SEED_*_PASSWORD`); cámbialas al entrar.

**Con IA real.** Escribe en `.env` la clave de un proveedor (por ejemplo `DEEPSEEK_API_KEY`) y ejecuta
`docker compose --profile completo up -d --force-recreate llm agente`. Sin clave, todo lo demás funciona y el agente
no responde.

> **Ojo:** los datos de ejemplo traen teléfonos inventados. No conectes una línea real de WhatsApp sobre esa base:
> los recordatorios y avisos saldrían a esos números. Usa una base limpia.

Si Docker responde «all predefined address pools have been fully subnetted», usa una subred propia:
`./instalar.sh --completo --subred 10.77.0.0/24`. Más detalle en [docs/instalacion.md](docs/instalacion.md).

## Despliegue en tu servidor

Necesitas un servidor Linux con Docker y Compose v2 (recomendado: 4 vCPU y 8 GB de RAM), un dominio apuntando a la
IP del servidor y los puertos 80 y 443 libres. La guía completa, con proxy HTTPS (Caddy), respaldos y actualización,
está en [docs/produccion.md](docs/produccion.md).

### Conectar WhatsApp

- **Por QR (Evolution API incluido):** crea la línea en Evolution, escanea el código desde WhatsApp ›
  Dispositivos vinculados y queda conectada a la bandeja de Chatwoot.
- **API oficial de Meta:** crea la app en Meta for Developers, registra el webhook y conecta la línea desde
  **Conexiones** en el panel.

Paso a paso en [docs/whatsapp.md](docs/whatsapp.md) y [docs/chatwoot.md](docs/chatwoot.md).

### Zona horaria y país

`ZONA_HORARIA` (por defecto `America/Bogota`) y `PAIS_FESTIVOS` (por defecto `CO`; `ninguno` los desactiva) se
definen en `.env`. Detalle de todas las variables en [docs/configuracion.md](docs/configuracion.md).

## Adáptalo a tu negocio

Casi todo se cambia desde el panel: servicios y precios, etapas del pipeline, roles y permisos, y el comportamiento
y el conocimiento de la IA. Para cambiar el código, [docs/personalizar.md](docs/personalizar.md) explica dónde vive
cada cosa y cómo adaptar el vocabulario a tu sector (por ejemplo, «servicio» por «inmueble» o «curso»).

## Estructura del repositorio

```
backend/          API del CRM (NestJS), trabajos en segundo plano y esquema de la base (sql/)
frontend-crm/     Panel web (Angular) y pestañas que se cargan dentro de Chatwoot (public/chatwoot/)
agente-ia/        Agente de IA: turnos, herramientas contra el CRM, salvaguardas, voz, pruebas y evaluación
contratos/        Modelo de datos, permisos y validaciones compartidos por la API, el panel y el agente
meta-simulador/   Simulador de la API de WhatsApp de Meta, para probar sin enviar mensajes reales
ops/              Chatwoot, Evolution, LiteLLM, Postgres y ejemplo de producción
e2e/              Pruebas de punta a punta del panel
scripts/          Datos de demostración y utilidades
docs/             Documentación (índice en docs/README.md)
docker-compose.yml  Toda la pila, con perfiles crm, completo y simulador
instalar.sh       Instalador de un solo comando
```

## Pruebas

```bash
cd backend && npm test          # API (PostgreSQL en memoria con PGlite)
cd agente-ia && npm test        # agente de IA
cd frontend-crm && npm test     # panel (Chrome sin ventana)
```

Cómo correr un solo archivo y qué necesita cada suite: [docs/pruebas.md](docs/pruebas.md). La integración continua
de GitHub compila y prueba todos los paquetes sin secretos.

## Proyectos que usa por dentro

Bizzgrowth CRM no reemplaza estos proyectos: los ejecuta con su imagen oficial, sin modificarla. Cada uno tiene su
propia licencia, distinta de la MIT de este repositorio. Las versiones fijadas y las licencias verificadas están en
[AVISOS-DE-TERCEROS.md](AVISOS-DE-TERCEROS.md).

| Proyecto | Para qué se usa | Licencia |
|---|---|---|
| [Chatwoot](https://github.com/chatwoot/chatwoot) | Bandeja de conversaciones del equipo | MIT (edición comunitaria) |
| [Evolution API](https://github.com/EvolutionAPI/evolution-api) | WhatsApp por QR | Apache-2.0 con condiciones adicionales |
| [LiteLLM](https://github.com/BerriAI/litellm) | Pasarela hacia los modelos de IA | MIT |
| [PostgreSQL](https://www.postgresql.org) y [pgvector](https://github.com/pgvector/pgvector) | Bases de datos | PostgreSQL License |
| [Redis](https://github.com/redis/redis) 7.2 | Colas y caché | BSD de 3 cláusulas |
| [Caddy](https://github.com/caddyserver/caddy) | Proxy con HTTPS (solo producción) | Apache-2.0 |

## Contribuir

Lee [CONTRIBUTING.md](CONTRIBUTING.md) (convenciones y cómo proponer cambios). Para reportar una vulnerabilidad,
usa los avisos de seguridad privados de GitHub: [SECURITY.md](SECURITY.md).

## Licencia

MIT, por Bizzgrowth. Ver [LICENSE](LICENSE) y [AVISOS-DE-TERCEROS.md](AVISOS-DE-TERCEROS.md).

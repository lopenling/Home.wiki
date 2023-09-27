## Production System 

- Vue for building frontend
- [Launch Darkly](https://launchdarkly.com/) for testing on production and release management

These four form the basis of the production system and are all seamlessly integrated with each other.

## Frontend

- Typescript
- [TailwindCSS](https://tailwindcss.com/)
- [Vue](https://vuejs.org/)
- [Vite](https://vitejs.dev/) for frontend tooling
- [Pinia](https://pinia.vuejs.org/) for state management
- [Metabase](https://www.metabase.com/) for reporting and dashboards

## Backend


- psql for relational datastore
- Hasura for API
- [AdonisJS](https://adonisjs.com/) if a backend framework is needed
- [TerminusDB](https://terminusdb.com/) if graph native or versioned datastore is required
- [Materialize](https://materialize.com/) if streaming query engine is needed

## DevOps
 
- Centralize all CI/CD and related processes and assets on Github
- Use Render for deploying everything except frontend
- Use Cloudflare Pages for frontend
- Use Cloudflare edge workers whenever it makes sense
- Run everything else on bare-metal
- Except when very small compute units are sufficient, in which case use cloud instances 
- Always "virtualize" cloud instances and bare-metal with docker

## Monitoring and Analytics

- [MixPanel](https://mixpanel.com/) for application analytics
- [Sentry](https://sentry.io/welcome/) for application error and performance monitoring
- [Smartlook](https://www.smartlook.com/) for application user behavior analytics
- [Prometheus](https://prometheus.io/) for log file analysis

## Misc

- When meaningful, we might want to use Rust (compiled to WASM) for client-side cases and edge worker
- Business rules should always be written in Python
[21:27, 20/12/2026] Serge Gogo: <div align="center">
 
<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0d1117,100:1f2a44&height=160&section=header&text=SERGE&fontSize=64&fontColor=e6edf3&fontAlignY=45&desc=Back-end%20%C2%B7%20Distributed%20Systems%20%C2%B7%20Go%20%C2%B7%20PHP&descSize=16&descAlignY=72&descAlign=50" width="100%"/>
 
</div>
 
Back-end developer building *SaaS for Brazilian automotive dealerships* at Revenda Mais, where software meets Brazilian tax law: NF-e, NFS-e, SEFAZ, and the 2026 tax reform (IBS/CBS).
 
I care about the part of a system nobody sees: how services talk to each other, how they fail, and how data stays consistent when a monolith is split apart. Most of what I know I learned by building it: rate limiters, circuit breakers, and concurrency pipelines in Go, broken on purpose and fixed again.
 
*Now:* migrating a monolith to microservices, and going deep on *Kubernetes*.
 
---
 
### Tools
 
| | |
|---|---|
| *Languages* | Go / PHP / JavaScript (Node.js) / SQL |
| *Back-end* | Laravel / REST APIs / Swoole / GORM |
| *Messaging* | Apache Kafka / AWS SQS / AWS SNS |
| *Architecture* | Microservices / API Gateway / Circuit Breaker / Rate Limiting |
| *Infra* | Docker / Docker Compose / Kubernetes / AWS |
| *Observability* | Grafana / Loki / Alloy / Prometheus (learning) |
| *Databases* | PostgreSQL / MySQL |
| *Front-end* | Vue / Quasar |
| *Version control* | Git / GitHub |
 
---
 
### Selected work

| | |
|---|---|
| **[API Gateway](https://github.com/serge1997/apigateway)**<br>API Gateway written in Go that protects microservices from overload and cascading failures. Per-service rate limiting (token bucket and sliding window), circuit breakers, retry with backoff and configurable middleware pipelines, all driven by a single YAML file with no code changes.<br>Go · Docker · YAML | **[go-ddd](https://github.com/serge1997/go-ddd)**<br>A Domain-Driven Design reference project in Go, showing how to keep business rules isolated from frameworks and databases. It covers aggregates referenced by ID, use cases with injected repositories, read DTOs, versioned migrations, and a transactional outbox with background workers.<br>Go · GORM · MySQL · Atlas |
| **[Restaurant ERP](https://github.com/serge1997/estaurant-erp-vue)**<br>Frontend for a restaurant and restaurant-chain ERP. It puts orders, tables, reservations, menus, recipe costing, stock, purchase requisitions, suppliers and kitchen printers in one system, so owners can drop the spreadsheets and scattered tools and run every location from the same place. Talks to a Laravel REST API.<br>Vue 3 · TypeScript · Pinia · PrimeVue · Vite · i18n | **[Restaurant ERP API](https://github.com/serge1997/restaurant-erp-backend)**<br>REST API behind the Restaurant ERP. It handles multi-restaurant data, authentication and permissions, orders, stock movements, purchasing and print jobs for kitchen printers.<br>PHP · Laravel · REST API |
 
---
 
### Currently studying
 
- *Kubernetes in Action*: next step is running my services locally on Kubernetes, with logs shipped through Alloy to Loki and metrics scraped by Prometheus, all in Grafana
- *Concurrency in Go*: producer-consumer pipelines, heartbeats, graceful shutdown
 
<div align="center">
 
<sub>Built by doing. Mostly by breaking things first.</sub>
 
</div>

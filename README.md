# platform-api-gateway (Gateway) - Ecossistema Hubinity - Planned

> Parte integrante do ecossistema distribuído Hubinity.
> ⚠️ **Status atual: Planned** — código de implementação ainda não foi escrito. Este README descreve o papel arquitetural pretendido conforme PRD seção 4 e roadmap em `docs/phases/`.

---

## 💻 Visão Geral

- **O que faz:** Gateway HTTP único posicionado na frente dos quatro backends do ecossistema (`hb-catalog-service`, `hb-support-service`, `hb-cashier-service`, `sc-order-service`). Consolida roteamento, rate-limit, CORS e validação global de JWT em uma única camada de borda.
- **Problema que resolve:** elimina a necessidade de cada serviço duplicar configuração de CORS/rate-limit/segurança, simplifica o ponto de exposição público (1 URL pública em vez de 4) e reduz a superfície de ataque centralizando enforcement de políticas.
- **Posicionamento no Ecossistema:** primeira camada de segurança e quota entre clientes externos (frontends Angular + totem) e os backends Spring Boot. Não armazena estado de negócio — apenas roteia.

## 🏗️ Papel na Arquitetura

- **Tipo de Componente:** Edge Gateway reativo (Spring Cloud Gateway, baseado em Netty + WebFlux).
- **Responsabilidades Principais (planejadas):**
  - Roteamento path-based para os 4 backends downstream.
  - Validação global do JWT (assinatura, expiração, issuer) antes de proxy.
  - Rate-limit por rota e por sujeito (token subject) usando Resilience4j.
  - CORS unificado com whitelist dos domínios oficiais dos frontends.
  - Circuit breaker por rota para evitar cascata de falha quando um backend afunda.
- **Limites e Fronteiras (Boundaries):** não implementa regra de negócio, não toca banco, não publica/consome eventos. Apenas headers, roteamento e enforcement.

## 🔗 Dependências e Comunicação (Planejadas)

### Serviços Internos da Hubinity

- **`hb-catalog-service`** — rota `/api/catalog/**` (REST).
- **`hb-support-service`** — rota `/api/support/**` (REST).
- **`hb-cashier-service`** — rota `/api/cashier/**` (REST).
- **`sc-order-service`** — rota `/api/orders/**` (REST).
- **`platform-iam` (Keycloak)** — fonte das chaves de assinatura JWT (JWKS endpoint) das realms `hibit` e `star-coffee`. Resolução multi-realm via `JwtIssuerAuthenticationManagerResolver`.

### Infraestrutura e Serviços Externos

- **Railway Hobby** — host de deploy (1 instância dedicada, ~$5/mês).
- **Better Stack / Grafana Cloud** — destino de logs estruturados e métricas Micrometer.

## 🛠️ Tecnologias e Ferramentas (Stack Prevista)

| Camada | Tecnologia | Versão |
| :--- | :--- | :--- |
| Linguagem | Java | 21 (LTS) |
| Build | Maven | 3.9+ |
| Framework | Spring Boot | 4.1 |
| Gateway | Spring Cloud Gateway | (compatível com Spring Boot 4.1) |
| Resiliência | Resilience4j | última estável |
| Runtime HTTP | Netty (via WebFlux) | embutido |
| Observabilidade | Micrometer + OpenTelemetry SDK | última estável |
| Container | Docker (multi-stage) | — |
| Deploy | Railway Hobby | — |

## 📐 Padrões de Projeto e Arquitetura do Código (Previstos)

- **Estilo Arquitetural:** Edge Gateway reativo, stateless, sem persistência local.
- **Padrões Relevantes:**
  - **API Gateway** (single entry point para múltiplos backends).
  - **Circuit Breaker** + **Rate Limiter** por rota via Resilience4j.
  - **Multi-tenant JWT validation** com `JwtIssuerAuthenticationManagerResolver` para suportar simultaneamente as realms `hibit` e `star-coffee`.
  - Configuração 100% declarativa via `application.yml` (rotas, predicados, filtros).

## 🗺️ Roadmap & Posição no Board

- **Fase do PRD:** Fase 5 — Hardening (PRD seção 9).
- **Tasks no board:**
  - `5.1` — Bootstrap `platform-api-gateway` (Spring Cloud Gateway).
  - `5.2` — Rotas + rate-limit + filtro JWT global.
- **Dependências bloqueadoras:** pelo menos 3 backends já em produção (`hb-catalog-service` + `hb-cashier-service` + `sc-order-service`, minimamente em staging). Antes disso o gateway não tem o que rotear.

## ⚙️ Variáveis de Ambiente (Previstas)

```bash
# Identidade da aplicação
SPRING_PROFILES_ACTIVE=staging
SERVER_PORT=8080

# JWT — multi-realm (Keycloak hospedado no platform-iam)
KEYCLOAK_ISSUER_HIBIT=https://iam.hubinity.app/realms/hibit
KEYCLOAK_ISSUER_STAR_COFFEE=https://iam.hubinity.app/realms/star-coffee

# URLs dos backends downstream (resolvidas em runtime)
CATALOG_BASE_URL=https://hb-catalog-service.up.railway.app
SUPPORT_BASE_URL=https://hb-support-service.up.railway.app
CASHIER_BASE_URL=https://hb-cashier-service.up.railway.app
ORDER_BASE_URL=https://sc-order-service.up.railway.app

# CORS
CORS_ALLOWED_ORIGINS=https://hb-catalog-web.vercel.app,https://hb-support-web.vercel.app,https://hb-cashier-web.vercel.app,https://sc-totem-web.netlify.app

# Rate limit (Resilience4j)
RATELIMIT_DEFAULT_RPS=50
RATELIMIT_TOTEM_RPS=10
```

## 🚀 Como Será Executado (Quando Implementado)

### Pré-requisitos

- JDK 21
- Maven 3.9+
- Variáveis de ambiente listadas acima
- Pelo menos um backend downstream acessível

### Execução (Será disponível após bootstrap da Fase 5)

```bash
# Subir local apontando para staging dos backends
SPRING_PROFILES_ACTIVE=local mvn spring-boot:run

# Build do container
docker build -t ghcr.io/hubinity/platform-api-gateway:dev .

# Smoke test após deploy
curl -i https://platform-api-gateway.up.railway.app/actuator/health
```

# 03 — OWASP NodeGoat (Node.js / Express + MongoDB)

Laboratório DevSecOps completo **sem mocks** aplicado ao **[OWASP NodeGoat](https://github.com/OWASP/NodeGoat)** — aplicação Node.js + MongoDB mantida pela OWASP para demonstrar vulnerabilidades OWASP Top 10 em arquiteturas MEAN/Express.

## Stack e Ferramentas Escolhidas

| Camada | Ferramenta | O que analisa neste projeto | Relatório (artefato) |
| :--- | :--- | :--- | :--- |
| **Código-fonte** | `OWASP/NodeGoat` (checkout oficial no CI) | Express + templates Swig + MongoDB | — |
| **SAST** | **Semgrep CE** (`p/javascript`, `p/owasp-top-ten`) | `target-app/app` e `server.js`: `eval()` (SSJS Injection), NoSQL Injection, XSS, cookies inseguros, SSRF | `semgrep_report.json` / `.sarif` |
| **SCA** | **Trivy `fs`** (`vuln`) | Dependências npm vulneráveis do NodeGoat (`package.json` / `package-lock.json`) | `trivy_sca_report.json` |
| **IaC** | **Trivy `config`** | `Dockerfile` do NodeGoat + `infra/docker-compose.yml` + `infra/kubernetes/` | `trivy_iac_report.json` |
| **Secrets** | **Trivy `fs`** (`secret`) | Auditoria de segredos hardcodeados, tokens e URIs MongoDB em `target-app/` | `trivy_secrets_report.json` |
| **DAST** | **OWASP ZAP** (`zap-baseline.py` / `zap-full-scan.py`) | NodeGoat + MongoDB rodando via Docker Compose em `http://127.0.0.1:4000` | `zap_report.xml` / `.json` / `.html` |
| **ASPM & SLA** | **OWASP DefectDojo API v2** | Produto `OWASP NodeGoat` / Engagement `DevSecOps CI/CD Pipeline` | `defectdojo_consolidated.json` |

## Arquitetura Multi-Gate & Enterprise Security Scorecard (Diferencial Lab 03)

O repositório do **NodeGoat** introduz um modelo inovador de **3 Quality Gates** e um motor de **Security Scorecard (0 a 100 pontos, Grados A a F)**:

1. **Gate A — Aviso Pre-Staging (SAST + SCA + IaC + Secrets):**
   - Executa antes de instanciar containers para detectar falhas estáticas e credenciais hardcodeadas (`continue-on-error: true`).
2. **Gate B — Aviso DAST Dinâmico (OWASP ZAP):**
   - Analisa a aplicação e banco MongoDB ativos em Staging (porta `4000`), detectando NoSQLi e SSJI em tempo de execução (`continue-on-error: true`).
3. **Gate C — Bloqueante de Cumplimiento & Scorecard Corporativo:**
   - Avalia a consolidação do DefectDojo API v2, triagem de falsos positivos e métricas corporativas de SLA (7d Críticas, 30d Altas, 90d Medias).
   - Calcula o **Security Scorecard** com penalidades ponderadas:
     - $Score = \max(0, 100 - (35 \times Crit + 15 \times High + 5 \times Med + 1 \times Low + 20 \times OverdueSLA))$
     - **Grado Mínimo para Produção:** `C` (≥ 70 pts) e **Zero SLAs Vencidos**. Bloqueia o deploy se reprovado.

## Diagramas (Objetivo 1)
- **1.a Arquitetura do Pipeline:** [`diagramas/1a_pipeline_devsecops.svg`](./diagramas/1a_pipeline_devsecops.svg)
- **1.b Fluxo ante uma Vulnerabilidade:** [`diagramas/1b_flujo_vulnerabilidad.svg`](./diagramas/1b_flujo_vulnerabilidad.svg)

## Como executar
1. Crie um repositório no GitHub com esta pasta.
2. Configure `DEFECTDOJO_URL` e `DEFECTDOJO_API_KEY` em **GitHub Secrets**.
3. Faça `git push` para `main` (o staging sobe automaticamente NodeGoat + MongoDB 4.4 via Docker Compose e roda o OWASP ZAP na porta `4000`).

## Estudo e Defesa
Consulte [`PERGUNTAS_E_RESPOSTAS.md`](./PERGUNTAS_E_RESPOSTAS.md) para perguntas específicas sobre o NodeGoat.

# 03 — OWASP NodeGoat (Node.js / Express + MongoDB)

Laboratório DevSecOps completo **sem mocks** aplicado ao **[OWASP NodeGoat](https://github.com/OWASP/NodeGoat)** — aplicação Node.js + MongoDB mantida pela OWASP para demonstrar vulnerabilidades OWASP Top 10 em arquiteturas MEAN/Express.

## Stack e Ferramentas Escolhidas

| Camada | Ferramenta | O que analisa neste projeto | Relatório (artefato) |
| :--- | :--- | :--- | :--- |
| **Código-fonte** | `OWASP/NodeGoat` (checkout oficial no CI) | Express + templates Swig + MongoDB | — |
| **SAST** | **Semgrep CE** (`p/javascript`, `p/owasp-top-ten`) | `target-app/app` e `server.js`: `eval()` (SSJS Injection), NoSQL Injection, XSS, cookies inseguros, SSRF | `semgrep_report.json` / `.sarif` |
| **SCA** | **Trivy `fs`** (`vuln,secret`) | Dependências npm vulneráveis do NodeGoat (`package.json` / `package-lock.json`) | `trivy_sca_report.json` |
| **IaC** | **Trivy `config`** | `Dockerfile` do NodeGoat + `infra/docker-compose.yml` + `infra/kubernetes/` | `trivy_iac_report.json` |
| **DAST** | **OWASP ZAP** (`zap-baseline.py` / `zap-full-scan.py`) | NodeGoat + MongoDB rodando via Docker Compose em `http://127.0.0.1:4000` | `zap_report.xml` / `.json` / `.html` |
| **ASPM** | **OWASP DefectDojo API v2** | Produto `OWASP NodeGoat` / Engagement `DevSecOps CI/CD Pipeline` | `defectdojo_consolidated.json` |

## Diagramas (Objetivo 1)
- **1.a Arquitetura do Pipeline:** [`diagramas/1a_pipeline_devsecops.svg`](./diagramas/1a_pipeline_devsecops.svg)
- **1.b Fluxo ante uma Vulnerabilidade:** [`diagramas/1b_flujo_vulnerabilidad.svg`](./diagramas/1b_flujo_vulnerabilidad.svg)

## Como executar
1. Crie um repositório no GitHub com esta pasta.
2. Configure `DEFECTDOJO_URL` e `DEFECTDOJO_API_KEY` em **GitHub Secrets**.
3. Faça `git push` para `main` (o staging sobe automaticamente NodeGoat + MongoDB 4.4 via Docker Compose e roda o OWASP ZAP na porta `4000`).

## Estudo e Defesa
Consulte [`PERGUNTAS_E_RESPOSTAS.md`](./PERGUNTAS_E_RESPOSTAS.md) para perguntas específicas sobre o NodeGoat.

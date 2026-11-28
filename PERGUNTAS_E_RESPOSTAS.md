# Perguntas e Respostas — 03 OWASP NodeGoat (Node.js + MongoDB)

Guia específico de estudo e defesa oral para o projeto **`03-owasp-nodegoat`**.

---

### 1. O que diferencia o OWASP NodeGoat do OWASP Juice Shop?
Enquanto o Juice Shop é uma SPA pesada (TypeScript + Angular), o **NodeGoat** é um projeto **Node.js + Express + MongoDB** enxuto e com renderização no servidor (*server-side templates*). Isso traz duas vantagens em DevSecOps:
1. Sobe rápido via Docker Compose (`nodegoat` + `mongo:4.4`), e
2. Permite ao **OWASP ZAP** rastrear formulários HTML clássicos (como `/login`, `/signup`) sem depender de renderização SPA em Angular.

### 2. Quais vulnerabilidades famosas do NodeGoat o Semgrep (SAST) detecta?
- **Server-Side JavaScript Injection (`eval()` / CWE-95):** em `app/routes/contributions.js`, o NodeGoat avalia entradas numéricas usando `eval(req.body.preTax)` em vez de `parseInt()`.
- **NoSQL Injection (`CWE-943`):** consultas MongoDB aceitando objetos JSON não sanitizados.
- **Cross-Site Scripting (XSS) e Open Redirect (`CWE-79` / `CWE-601`).**
- **Cookies de sessão sem flags `HttpOnly` / `Secure`.**

### 3. Por que o staging precisa de dois contêineres (`nodegoat` + `mongo`)?
Porque o NodeGoat depende de um banco **MongoDB** ativo para inicializar as coleções de usuários e responder às rotas HTTP. Em `infra/docker-compose.yml`, o serviço `nodegoat` conecta a `mongodb://mongo:27017/nodegoat` dentro da rede isolada do Docker Compose — e ao final do DAST o workflow executa `docker compose down -v` para não deixar dados residuais no runner.

### 4. Como o Trivy cobre duas camadas diferentes (SCA e IaC) no NodeGoat?
- **`2b. SCA (Trivy fs)`:** lê `package.json` / `package-lock.json` do NodeGoat e lista dezenas de CVEs reais em pacotes antigos (Express, Lodash, Marked, Swig, etc.).
- **`2c. IaC (Trivy config)`:** audita o `Dockerfile`, `docker-compose.yml` e `infra/kubernetes/deployment.yaml`, alertando sobre contêiner privilegiado (`privileged: true`), execução como `root` e ausência de limites de CPU/memória.

### 5. O que o OWASP ZAP encontra no NodeGoat sem precisar de login autenticado?
Mesmo em um scan não autenticado sobre `http://127.0.0.1:4000`, o ZAP detecta cabeçalhos HTTP de segurança ausentes (`Content-Security-Policy`, `X-Frame-Options`, `X-Content-Type-Options`), cookies de sessão sem `HttpOnly` / `SameSite`, divulgação de `X-Powered-By: Express` e vetores de XSS/injeção nos formulários públicos de `/login` e `/signup`.

### 6. Qual é o papel do DefectDojo e por que usamos `reimport-scan`?
O cliente `scripts/defectdojo_import.py` envia os 4 relatórios reais (`semgrep_report.json`, `trivy_sca_report.json`, `trivy_iac_report.json` e `zap_report.xml`) ao endpoint `POST /api/v2/reimport-scan/` com `close_old_findings=true`. Assim, quando o time corrige por exemplo o `eval()` em `contributions.js` e faz um novo push, o DefectDojo detecta que o achado sumiu e fecha-o automaticamente como **`Mitigated`**.

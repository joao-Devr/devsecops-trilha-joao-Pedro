# Bloco 4 – Documentação da Pipeline DevSecOps

**Nome:** João Pedro Campolina Rodrigues

- **Repositório:** https://github.com/joao-Devr/devsecops-trilha-joao-Pedro
- **Aplicação publicada (Render):** https://devsecops-trilha-joao-pedro.onrender.com

---



## 1. Visão geral da pipeline

A pipeline roda no GitHub Actions a cada push e a cada pull request. Três verificações de segurança (gates) rodam em paralelo e, só se todas passarem, o deploy no Render é disparado, e apenas em push na branch main.

**Aplicação-alvo:** API de tarefas em Node.js/Express (`app/app-student`), empacotada em Docker. O código-base da mentoria continha vulnerabilidades plantadas de propósito.

**Por que em paralelo:** se um scanner falha, os outros continuam rodando e o desenvolvedor vê todos os problemas de uma vez, em vez de corrigir um por rodada.

**Como a pipeline reage a um achado crítico:** o job do scanner termina com erro (código de saída 1) e fica vermelho. Como o job deploy declara `needs: [semgrep, gitleaks, trivy]`, ele fica *skipped* e **o deploy não acontece**. Código vulnerável não chega à produção.

```mermaid
flowchart LR
    A[push / pull request] --> B[Semgrep<br/>SAST]
    A --> C[Gitleaks<br/>segredos]
    A --> D[Trivy<br/>imagem + dependências]
    B --> E{todos funcionaram?}
    C --> E
    D --> E
    E -- sim, push na main --> F[Deploy no Render<br/>via deploy hook]
    E -- não --> G[Pipeline vermelha e<br/>deploy não acontece]
```
---

## 2. O que cada gate verifica e por que foi configurado assim

### 2.1 Semgrep (SAST, análise estática do código)

- **O que verifica:** padrões inseguros no código-fonte, sem executá-lo (por exemplo `eval` sobre entrada do usuário, execução de comandos com texto concatenado, leitura de arquivos com nome vindo da requisição, ausência de proteção CSRF, Dockerfile sem usuário não-root).
- **Como foi configurado:** `semgrep scan --error --config auto app/app-student/`
  - `--config auto`: usa o conjunto de regras recomendado pelo próprio Semgrep para as linguagens do projeto.
  - `--error`: faz o job **falhar** quando existe achado; sem essa flag o Semgrep apenas lista e a pipeline ficaria verde.

### 2.2 Gitleaks (detecção de segredos)

- **O que verifica:** senhas, chaves de API e tokens commitados no repositório.
- **Como foi configurado:** `actions/checkout` com `fetch-depth: 0` e `gitleaks/gitleaks-action@v3`.
  - `fetch-depth: 0` baixa **todo o histórico** do git. Um segredo apagado em um commit posterior continua no histórico e continua exposto; com esse comando o Gitleaks o encontra a vulnerabilidade.
  - O `GITHUB_TOKEN` é o token automático do GitHub que a action usa para funcionar.

### 2.3 Trivy (imagem Docker e dependências, SCA)

- **O que verifica:** vulnerabilidades conhecidas (CVEs) no **sistema operacional da imagem** e nas **bibliotecas** do projeto (como `lodash` e `jsonwebtoken`).
- **Como foi configurado:** a imagem é construída no próprio job (`docker build -t my-app-image:latest`) e escaneada em dois passos:
  1. **Tabela no log** (`format: table`, `exit-code: 0`): mostra todos os achados no log da execução, sem bloquear. Serve para entender o que foi encontrado.
  2. **SARIF, o gate** (`format: sarif`, `exit-code: 1`): gera o relatório enviado para a aba *Security* do GitHub e **derruba o job** se houver achado bloqueante.
- **Parâmetros e motivos:**

| Parâmetro | Motivo |
|---|---|
| `severity: CRITICAL,HIGH` | O gate bloqueia só o que é grave; severidades média e baixa não travam a entrega. |
| `vuln-type: os,library` | Cobre o sistema operacional da imagem e as dependências da aplicação. |
| `ignore-unfixed: true` | Ignora vulnerabilidades que ainda não têm correção publicada: o gate falha apenas quando existe algo que o desenvolvedor **consegue** corrigir. |
| `limit-severities-for-sarif: true` | No formato SARIF a action ignora o filtro `severity` e considera todas as severidades; essa opção faz o filtro valer também no SARIF. |
| `exit-code: 1` | Transforma o achado em falha do job (o gate). |

---

## 3. Vulnerabilidades encontradas e como foram corrigidas

### 3.1 Semgrep: 8 achados bloqueantes na primeira execução

Principais achados e correções (o Semgrep reportou 8 no total, em 12 arquivos analisados):

| Onde | Problema | Correção |
|---|---|---|
| `routes/tasks.js` | `eval(expr)` executava texto vindo da URL (**injeção de código**). | Filtro seguro: o parâmetro é convertido em texto e usado em uma busca com `includes()` nos campos `title` e `owner`. |
| `routes/network.js` | `exec("ping -c 2 " + host)` concatenava a entrada em um comando de shell (**injeção de comando**). | Troca por `execFile("ping", ["-c", "2", host])`, que não usa shell e passa argumentos em array, mais validação do host com regex (`^[a-zA-Z0-9][a-zA-Z0-9.-]{0,252}$`). |
| `routes/files.js` | `path.join(UPLOADS_DIR, req.params.filename)` permitia `../` (**path traversal**, leitura de arquivos fora de `uploads/`). | O nome do arquivo é limpo com `replace(/[^a-zA-Z0-9._-]/g, "")`, removendo barras e sequências de subida de diretório. |
| `server.js` | Nenhuma proteção **CSRF**. | `csurf` com `cookie-parser`. |
| `Dockerfile` | Container rodando como **root**. | `USER node` (usuário não privilegiado que já existe na imagem oficial do Node). |

### 3.2 Trivy: imagem e dependências

| Achado | Correção | Resultado |
|---|---|---|
| Imagem base `node:14` (**Debian 10**, sem suporte): **566** vulnerabilidades CRITICAL/HIGH no sistema operacional. | Troca para `node:24-slim` (Debian 12). | Caiu para **35**, todas **sem correção publicada** pela distribuição (coluna *Fixed Version* vazia); por isso o gate usa `ignore-unfixed`. |
| `lodash 4.17.15` (4 achados) | Atualizado para a versão mais recente. | Achados resolvidos. |
| `jsonwebtoken 8.5.1` (1 achado) | Atualizado para a série 9.x. | Achado resolvido. |
| Pacotes internos do npm da imagem (`undici`, `brace-expansion`) | `RUN npm install -g npm@latest` no Dockerfile. | Achados resolvidos. |

### 3.3 Gitleaks: segredos

O Gitleaks **não detectou vazamento**. O arquivo `src/config.js` contém `JWT_SECRET` e chaves de exemplo da AWS em texto puro. Como são valores de exemplo conhecidos, o scanner tende a ignorá-los.


---

## 4. Deploy automático no Render

**Configuração do serviço (Render, plano gratuito):**

1. **Web Service** conectado ao repositório do GitHub, branch `main`.
2. **Runtime: Docker**, usando o `Dockerfile` do projeto (`app/app-student/Dockerfile`, contexto `app/app-student`).
3. **Auto-Deploy desligado:** o Render não publica por conta própria a cada commit. A publicação só acontece quando a pipeline chama o *deploy hook*, ou seja, **depois dos gates**.
4. **Health Check Path:** `/health`.
5. **Variável de ambiente** configurada no painel do Render, sem segredo no código.

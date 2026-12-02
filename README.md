# Quality Gates em pipelines CI/CD

**Um estudo de caso experimental utilizando testes automatizados de API**

Projeto desenvolvido no contexto do Trabalho de Conclusão de Curso (TCC) de Ciência da Computação da Universidade Estadual de Santa Cruz (UESC).

O repositório reúne uma aplicação de gerenciamento de produtos, uma suíte automatizada de testes de API e um pipeline CI/CD que utiliza os resultados dos testes como critérios objetivos de aprovação ou bloqueio de versões.

| Suíte automatizada | Testes críticos | Versões avaliadas | Critérios do Quality Gate |
|:---:|:---:|:---:|:---:|
| 18 | 6 | 5 | 3 |

## Objetivo

Implementar e avaliar a efetividade de um **Quality Gate baseado em testes automatizados de API em um pipeline CI/CD**, utilizando critérios objetivos para controle da qualidade antes das etapas posteriores do pipeline e considerando práticas do Software Quality Maturity Model Integration (SQMMI).

O estudo investiga três questões:

- **QP1:** A suíte automatizada de testes de API é capaz de detectar os defeitos introduzidos nas versões experimentais?
- **QP2:** As decisões de aprovação ou bloqueio produzidas pelo Quality Gate correspondem às decisões esperadas para cada versão?
- **QP3:** De que forma cada critério definido para o Quality Gate influencia a decisão de aprovação ou bloqueio das versões?

## Tecnologias

| Camada | Tecnologia |
|---|---|
| Backend | Node.js + Express |
| Banco de dados | PostgreSQL 16 |
| Frontend | React + Vite |
| Automação de testes de API | Java + REST Assured + JUnit 5 |
| Gerenciamento de dependências e execução dos testes | Maven |
| Controle de versão | Git |
| Pipeline CI/CD | GitHub Actions |
| Avaliação do Quality Gate | Bash |
| Contêineres | Docker + Docker Compose |
| Publicação de evidências | GitHub Pages |

O frontend integra a aplicação base, mas a avaliação experimental concentra-se na API REST de gerenciamento de produtos.

## Arquitetura e fluxo de execução

```mermaid
flowchart TD
    A[Selecionar versão experimental] --> B[Preparar ambiente]
    B --> C[Inicializar PostgreSQL e API REST]
    C --> D[Executar suíte automatizada de API]
    D --> E[Coletar resultados dos testes]
    E --> F{Quality Gate}
    F -->|Todos os critérios atendidos| G[Aprovar versão]
    F -->|Algum critério não atendido| H[Bloquear versão]
    G --> I[Construir imagem Docker do backend]
    G --> J[Registrar evidências]
    H --> J
```

O GitHub Actions orquestra a preparação do ambiente, a execução da suíte, a coleta dos resultados e a avaliação do Quality Gate. A construção da imagem Docker do backend depende do sucesso do job de testes.

O mecanismo de controle separa duas responsabilidades:

- **Testes automatizados:** produzem evidências sobre o comportamento da API.
- **Quality Gate:** interpreta essas evidências segundo critérios previamente estabelecidos e determina se a versão pode avançar.

Não há implantação em produção no escopo experimental.

## Quality Gate

A decisão considera três critérios obrigatórios:

| Critério | Condição de aprovação |
|---|---|
| C1 — Criticidade | 100% dos casos de teste classificados como críticos aprovados |
| C2 — Aprovação global | Pelo menos 90% da suíte total aprovada |
| C3 — Respostas HTTP | Nenhuma resposta HTTP 5xx inesperada |

Os critérios são avaliados de forma conjuntiva, sem atribuição de pesos:

```text
Aprovar = C1 E C2 E C3
Bloquear = pelo menos um critério não atendido
```

Uma falha em um teste não crítico, por si só, não implica necessariamente o bloqueio da versão. Os valores-limite foram definidos para o contexto deste estudo e não constituem parâmetros universais de qualidade.

### Implementação

| Componente | Responsabilidade |
|---|---|
| `QualityGateListener` | Consolidar os resultados dos testes, incluindo testes críticos, aprovados, reprovados e abortados |
| `Unexpected5xxFilter` | Identificar e registrar respostas HTTP 5xx inesperadas |
| `quality-gate.properties` | Armazenar os indicadores consolidados utilizados na decisão |
| `unexpected-5xx.log` | Registrar ocorrências de respostas HTTP 5xx inesperadas |
| `quality-gate.sh` | Avaliar os três critérios e retornar `exit 0` (aprovação) ou `exit 1` (bloqueio) |

A etapa de execução da suíte utiliza `continue-on-error: true` para que uma falha de teste não interrompa imediatamente a avaliação. A etapa do Quality Gate utiliza `if: always()` para avaliar os resultados mesmo quando há testes reprovados. O job de construção da imagem Docker depende do job `testes-api` por meio de `needs: testes-api`.

## Suíte automatizada de testes

A suíte contempla **18 casos de teste**, incluindo cenários positivos e negativos relacionados ao cadastro, à consulta, à atualização e à exclusão de produtos. São verificadas respostas HTTP, dados retornados, validações de entrada e persistência das operações.

Os seis casos classificados como críticos são identificados pela anotação `@Tag("critical")`:

| ID | Caso de teste |
|---|---|
| TF-00 | Validar status do sistema |
| TF-01 | Cadastrar produto com dados válidos |
| TF-02 | Atualizar produto com dados válidos |
| TF-03 | Excluir produto e confirmar exclusão |
| TF-04 | Listar todos os produtos |
| TF-05 | Listar produto específico |

## Desenho experimental

O trabalho caracteriza-se como uma pesquisa aplicada, de abordagem quantitativa descritiva, conduzida por meio de um estudo de caso experimental.

Cinco versões controladas da aplicação foram submetidas à mesma suíte, aos mesmos critérios e ao mesmo processo automatizado de execução. V0 representa a versão estável utilizada como referência; V1 a V4 contêm defeitos introduzidos propositalmente.

| Versão | Caracterização | Testes relacionados | Decisão esperada |
|---|---|---|---|
| V0 | Versão estável, sem defeitos introduzidos | Todos | Aprovar |
| V1 | Exclusão de produto retorna HTTP 200 em vez de 204 | TF-03 | Bloquear |
| V2 | Alteração nas validações de atualização de produto | TF-15 e TF-16 | Bloquear |
| V3 | Atualização de produto inexistente retorna HTTP 500 em vez de 404 | TF-11 | Bloquear |
| V4 | Cadastro com preço negativo retorna HTTP 422 em vez de 400 | TF-08 | Aprovar |

Os defeitos, os casos de teste relacionados e as decisões esperadas foram estabelecidos previamente à execução dos experimentos.

## Resultados experimentais

| Versão | Testes aprovados | Aprovação | C1 | C2 | C3 | Decisão |
|---|---:|---:|:---:|:---:|:---:|---|
| V0 | 18/18 | 100,00% | Sim | Sim | Sim | Aprovada |
| V1 | 17/18 | 94,44% | Não | Sim | Sim | Bloqueada |
| V2 | 16/18 | 88,89% | Sim | Não | Sim | Bloqueada |
| V3 | 17/18 | 94,44% | Sim | Sim | Não | Bloqueada |
| V4 | 17/18 | 94,44% | Sim | Sim | Sim | Aprovada |

| Medida | Resultado |
|---|---:|
| Defeitos detectados | 4/4 (100%) |
| Versões com bloqueio esperado corretamente bloqueadas | 3/3 (100%) |
| Decisões correspondentes às esperadas | 5/5 |
| Versões com bloqueio esperado aprovadas indevidamente | 0 |
| Versões com aprovação esperada bloqueadas indevidamente | 0 |
| Tempo médio de execução da suíte | 2,520 s |
| Tempo médio total do pipeline | 63,2 s |

Os resultados demonstram que, nas condições avaliadas, cada critério influenciou individualmente a decisão do Quality Gate. A versão V4 evidencia que detectar uma falha não implica necessariamente bloquear a versão, desde que os três critérios permaneçam atendidos.

Os percentuais apresentados referem-se exclusivamente ao conjunto experimental. As medidas temporais são descritivas e não constituem critérios do Quality Gate nem uma avaliação de desempenho ou escalabilidade.

## Relação com o SQMMI

O SQMMI foi utilizado como referencial para relacionar a implementação a práticas de qualidade e testes de software.

| Área do modelo | Evidência no experimento |
|---|---|
| Execução | Especificação e execução dos casos de teste e registro dos resultados individuais |
| Organização | Indicadores objetivos, classificação por criticidade e critérios para liberação de versões |
| Automação e Melhoria Contínua | Automação dos testes, coleta de indicadores e decisão de aprovação ou bloqueio integrada ao CI/CD |

Essa correspondência não constitui uma avaliação formal de maturidade nem atribui um nível SQMMI à implementação ou a uma organização.

## Estrutura do repositório

```text
.
├── backend/
│   ├── src/
│   │   ├── app.js
│   │   ├── server.js
│   │   ├── controllers/
│   │   ├── routes/
│   │   └── db/
│   │       ├── pool.js
│   │       └── init.sql
│   ├── Dockerfile
│   └── package.json
├── frontend/
│   ├── src/
│   ├── Dockerfile
│   ├── nginx.conf
│   └── package.json
├── api-tests/
│   ├── pom.xml
│   ├── scripts/
│   │   └── quality-gate.sh
│   └── src/
│       └── test/
│           └── java/
├── .github/
│   └── workflows/
│       └── ci.yml
├── docker-compose.yml
└── README.md
```

## Reprodução do experimento

### 1. Clonar o repositório

```bash
git clone https://github.com/ThallesCerqueira/project-tcc-quality-gates.git
cd project-tcc-quality-gates
```

### 2. Selecionar a versão experimental

Os commits abaixo identificam as versões documentadas no TCC:

| Versão | Branch | Commit |
|---|---|---|
| V0 | `main` | `79876c2` |
| V1 | `experimento/v1-critico` | `b7081e7` |
| V2 | `experimento/v2-abaixo-90` | `8612512` |
| V3 | `experimento/v3-http-5xx` | `f033cca` |
| V4 | `experimento/v4-nao-critico` | `020e71a` |

Para reproduzir o estado exato da versão V0, por exemplo:

```bash
git fetch --all
git checkout --detach 79876c2
```

Substitua o commit pelo correspondente à versão desejada.

### 3. Executar localmente

Pré-requisitos: Git, Docker com Docker Compose, JDK e Maven compatíveis com o `pom.xml` da suíte de testes.

O arquivo `docker-compose.yml` contém a configuração de contêineres da aplicação. Consulte-o para verificar as variáveis de ambiente e portas antes de iniciar os serviços:

```bash
docker compose up -d --build
```

O pipeline experimental utiliza a API na porta `3001`. Se a configuração local disponibilizar a API nesse endereço, confirme que o serviço está pronto:

```bash
curl --fail http://localhost:3001/health
```

Com a API em execução e a base de dados preparada conforme o projeto, execute a suíte:

```bash
cd api-tests
BASE_URL=http://localhost:3001 APP_VERSION=local mvn clean test
```

Após a conclusão da suíte, avalie os critérios:

```bash
bash scripts/quality-gate.sh
```

**Atenção:** nas versões com defeitos introduzidos, a execução do Maven pode retornar erro devido aos testes reprovados. Isso é esperado; a avaliação do Quality Gate deve ser executada separadamente, conforme a lógica do pipeline.

### 4. Execução no GitHub Actions

O fluxo automatizado está definido em `.github/workflows/ci.yml`. Consulte os gatilhos configurados nesse arquivo e as execuções disponíveis na aba [Actions](https://github.com/ThallesCerqueira/project-tcc-quality-gates/actions).

## Relatórios e evidências

Os relatórios HTML registram a versão, a branch, o commit, o número da execução, os resultados individuais dos testes, os indicadores de qualidade, a avaliação dos três critérios e a decisão final do Quality Gate.

- [Relatório da versão V0 (main)](https://thallescerqueira.github.io/project-tcc-quality-gates/main/)
- [Repositório do projeto](https://github.com/ThallesCerqueira/project-tcc-quality-gates)

Os relatórios das demais versões seguem o padrão de publicação documentado no TCC:

```text
https://thallescerqueira.github.io/project-tcc-quality-gates/{nome-da-branch}/
```

A associação entre versão, branch, commit e relatório permite rastrear as evidências e identificar o estado do código utilizado em cada experimento.

## Limitações e trabalhos futuros

O experimento utilizou uma aplicação controlada, quatro defeitos artificiais relacionados a comportamentos já cobertos pela suíte e uma execução considerada na análise por versão. Os critérios foram adaptados ao contexto do estudo; portanto, os resultados não devem ser generalizados para outros sistemas ou processos de entrega.

Como possibilidades de evolução, destacam-se:

- Avaliação em aplicações de maior porte e com maior diversidade de defeitos.
- Incorporação de critérios adicionais de cobertura, segurança e desempenho.
- Realização de múltiplas execuções para análise de estabilidade e custo temporal.
- Integração do mecanismo a processos reais de testes de software, considerando planejamento, documentação, infraestrutura de automação e preparação das equipes.

## Referências principais

- JANUS, A. et al. *The 3C Approach for Agile Quality Assurance*. 2012.
- GLUHAK, M.; PAVLIČ, L. *A Quality Gate Role in a Software Delivery Pipeline*. 2022. [Artigo](https://ceur-ws.org/Vol-3237/paper-glu.pdf).
- CAPILLA, R. et al. *The Role of Quality Gates in CI Pipelines*. 2026. [Preprint](https://ssrn.com/abstract=6670535).
- GOLMOHAMMADI, A.; ZHANG, M.; ARCURI, A. *Testing RESTful APIs: A Survey*. 2023. [DOI](https://doi.org/10.1145/3617175).
- ARCURI, A. *RESTful API Automated Test Case Generation with EvoMaster*. 2019. [DOI](https://doi.org/10.1145/3293455).
- WANG, Y. et al. *Test Automation Maturity Improves Product Quality*. 2022. [DOI](https://doi.org/10.1016/j.jss.2022.111259).
- SPILLNER, A.; LINZ, T.; SCHAEFER, H. *Software Testing Foundations*. 4. ed. 2014.
- CBQS. *SQMMI — Software Quality Maturity Model Integration*. 2019. [Modelo](https://cbqs.com.br/sqmmi-integracao-do-modelo-de-maturidade-de-qualidade-de-software/).

A fundamentação completa e as demais referências bibliográficas estão apresentadas no TCC.

## Informações acadêmicas

| | |
|---|---|
| **Autor** | Thalles Cerqueira Santos |
| **Orientador** | Prof. Me. José Alfredo Santos de Souza |
| **Instituição** | Universidade Estadual de Santa Cruz (UESC) |
| **Curso** | Bacharelado em Ciência da Computação |
| **Ano** | 2026 |
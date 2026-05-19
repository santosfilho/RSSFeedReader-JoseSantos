<!--
  Sync Impact Report
  ==================
  Version: N/A → 1.0.0
  Princípios modificados: Nenhum (criação inicial)
  Seções adicionadas: Core Principles (5), Restrições Técnicas, Fluxo de Desenvolvimento, Governance
  Seções removidas: Nenhuma
  Templates verificados:
    - .specify/templates/plan-template.md ✅ (Constitution Check alinhado)
    - .specify/templates/spec-template.md ✅ (requisitos funcionais alinhados)
    - .specify/templates/tasks-template.md ✅ (fases compatíveis com princípios)
  Follow-up TODOs: Nenhum
-->

# RSSFeedReader Constitution

## Core Principles

### I. Segurança por Design

- Todo input externo (URLs, dados de formulário, payloads de API) DEVE ser
  validado e sanitizado antes de processamento.
- CORS DEVE ser configurado explicitamente para permitir apenas origens
  conhecidas (frontend Blazor) — nunca usar `AllowAnyOrigin` em produção.
- Secrets e credenciais NUNCA DEVEM ser armazenados em código-fonte ou
  ficheiros de configuração versionados; usar variáveis de ambiente ou
  user-secrets.
- Dependências DEVEM ser verificadas contra vulnerabilidades conhecidas
  (CVEs) antes de serem adicionadas ao projeto.
- Respostas de API NUNCA DEVEM expor stack traces ou detalhes internos em
  ambientes não-desenvolvimento.

**Rationale**: A aplicação processa URLs externas e comunica via HTTP entre
frontend e backend. Falhas de segurança neste contexto expõem o sistema a
SSRF, XSS e exfiltração de dados.

### II. Qualidade de Código

- Todo código DEVE compilar sem warnings (`TreatWarningsAsErrors` ativo).
- Naming conventions do .NET DEVEM ser seguidas: PascalCase para membros
  públicos, camelCase para parâmetros e variáveis locais.
- Código duplicado DEVE ser extraído para métodos ou classes partilhadas
  quando ocorre mais de duas vezes.
- Métodos DEVEM ter no máximo 30 linhas de lógica; ultrapassar este limite
  indica necessidade de decomposição.
- Nullable reference types DEVEM estar habilitados e todos os warnings
  resolvidos.

**Rationale**: Código limpo e consistente reduz bugs, facilita code review
e permite que qualquer membro da equipa compreenda e modifique o código
com confiança.

### III. Manutenibilidade e Clareza

- Código DEVE ser autoexplicativo; comentários são reservados para decisões
  não óbvias ou workarounds temporários.
- Cada classe e método DEVE ter uma única responsabilidade claramente
  identificável (Single Responsibility Principle).
- Dependências entre camadas DEVEM fluir numa direção: UI → Services → Models.
  Referências inversas são proibidas.
- Ficheiros DEVEM ser organizados por funcionalidade (feature-based) e não
  por tipo técnico quando a estrutura do projeto permitir.
- Refactoring DEVE ser feito incrementalmente — nunca acumular dívida técnica
  além de um sprint.

**Rationale**: Um projeto mantível permite evolução incremental (MVP →
Extended-MVP → Produção) sem reescritas completas, alinhado com a
estratégia de entrega definida nos documentos do projeto.

### IV. Separação de Responsabilidades

- Backend (ASP.NET Core Web API) DEVE ser responsável exclusivamente por
  lógica de negócio, persistência e comunicação com serviços externos.
- Frontend (Blazor WebAssembly) DEVE ser responsável exclusivamente por
  apresentação, interação com o utilizador e chamadas à API.
- Modelos de domínio partilhados DEVEM residir num projeto ou namespace
  comum, sem lógica de UI ou infraestrutura.
- Controladores/endpoints DEVEM ser finos: receber request, delegar a um
  serviço, retornar response. Lógica de negócio em controllers é proibida.
- Configuração de ambiente (URLs, portas, CORS origins) DEVE ser
  externalizada em `appsettings.json` ou variáveis de ambiente.

**Rationale**: A arquitetura Web API + Blazor WASM exige fronteiras claras
para permitir desenvolvimento paralelo do frontend e backend e
substituição futura de qualquer camada sem impacto nas demais.

### V. Desenvolvimento Incremental e Testável

- Cada incremento de funcionalidade DEVE ser independentemente testável e
  demonstrável ao utilizador.
- MVP primeiro: implementar a funcionalidade mínima funcional antes de
  adicionar complexidade.
- Armazenamento em memória é aceitável para MVP; a transição para
  persistência DEVE ser feita sem alterar interfaces de serviço (program to
  interfaces).
- Cada endpoint de API DEVE ser verificável via ferramenta HTTP (curl,
  Postman, .http files) antes de integrar com o frontend.
- Funcionalidades futuras (polling, persistência, feed parsing) DEVEM ser
  projetadas como extensões — nunca como modificações de código existente
  (Open/Closed Principle).

**Rationale**: O projeto segue uma abordagem MVP → Extended-MVP → Produção.
Cada fase deve adicionar valor verificável sem quebrar funcionalidades
anteriores.

## Restrições Técnicas

- **Runtime**: .NET 8+ (LTS) para backend e frontend.
- **Frontend**: Blazor WebAssembly (standalone); páginas de template
  (Counter, Weather, Home) DEVEM ser removidas antes da implementação.
- **Backend**: ASP.NET Core Web API com Minimal APIs ou Controllers.
- **Parsing de feeds** (Extended-MVP): `System.ServiceModel.Syndication`.
- **Persistência** (pós-MVP): EF Core + SQLite.
- **Testes**: xUnit como framework de testes; Moq ou NSubstitute para mocks.
- **Plataforma**: A aplicação DEVE executar em Windows, macOS e Linux sem
  alterações de código.

## Fluxo de Desenvolvimento

- Implementação segue a ordem: Setup → Foundational → User Stories (por
  prioridade P1, P2, P3...).
- Cada User Story DEVE ser completada e verificada antes de iniciar a
  seguinte, salvo quando tarefas são marcadas como paralelizáveis `[P]`.
- Antes de abrir Pull Request, o código DEVE:
  1. Compilar sem warnings.
  2. Passar todos os testes existentes.
  3. Ter sido verificado manualmente no browser (frontend) ou via HTTP
     (backend).
- Commits DEVEM seguir Conventional Commits: `feat:`, `fix:`, `docs:`,
  `refactor:`, `test:`, `chore:`.
- Branches DEVEM seguir o padrão `###-feature-name` conforme definido pelo
  workflow Spec Kit.

## Governance

- Esta constituição tem precedência sobre todas as outras práticas do
  projeto. Em caso de conflito, este documento prevalece.
- Emendas requerem: documentação da alteração, justificação, e atualização
  do versionamento semântico.
- Procedimento de emenda:
  1. Propor alteração com justificação.
  2. Verificar impacto nos templates (plan, spec, tasks).
  3. Atualizar a versão da constituição.
  4. Registar no Sync Impact Report.
- Revisão de conformidade: cada PR DEVE verificar aderência aos princípios
  definidos neste documento.
- Complexidade adicional DEVE ser justificada contra o princípio de
  desenvolvimento incremental.

**Version**: 1.0.0 | **Ratified**: 2026-05-19 | **Last Amended**: 2026-05-19

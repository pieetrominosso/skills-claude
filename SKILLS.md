# Skills do Claude

Lista das skills organizadas por grupo. A coluna **Origem** indica o plugin ou a fonte de cada skill (não tenho URL pública de cada uma, então uso o nome do plugin ou da fonte).

---

## 1. Pesquisa, memória e configuração

Origem: Anthropic (embutidas no Claude)

| Skill | Origem | Para que serve |
|---|---|---|
| deep-research | Anthropic | Pesquisa em várias fontes e relatório narrativo sintetizado |
| import-memory | Anthropic | Importa uma exportação de memória de outro assistente |
| morning | Anthropic | Gera o briefing da manhã como artifact ou tarefa recorrente |
| skill-creator | Anthropic | Cria, melhora e testa skills |
| artifact-emulator | Anthropic | Visualiza e checa artifacts como o usuário veria |
| product-self-knowledge | Anthropic | Consulta informações atuais sobre produtos Anthropic |
| setup-claude | Anthropic | Configuração guiada: escolhe papel, plugin e conectores |
| explain-usage | Anthropic | Mostra para onde foram os tokens da sessão |
| artifact-design | Anthropic | Orientação de design para artifacts |
| artifact-capabilities | Anthropic | Capacidades de runtime para artifacts publicados |

---

## 2. AnimatedWebs (plugin de templates e design)

Origem: plugin `animatedwebs`

| Skill | Origem | Para que serve |
|---|---|---|
| save | animatedwebs | Salva template, componente ou fundo nos favoritos |
| hero | animatedwebs | Cria uma hero section cinematográfica |
| style | animatedwebs | Aplica um design system (cor, tipografia, raio) |
| request | animatedwebs | Pede ao time um template que não existe na biblioteca |
| gradient | animatedwebs | Adiciona gradiente WebGL animado ao hero |
| component | animatedwebs | Adiciona componente animado da UI Library |
| browse | animatedwebs | Navega templates por estilo ou setor |
| background | animatedwebs | Adiciona fundo de vídeo em loop ao hero |
| design | animatedwebs | Conecta o Design Studio ao Claude Code |
| site | animatedwebs | Monta um site completo a partir de um template |
| animatedwebs-hero | animatedwebs | Hero cinematográfico para site existente |
| animatedwebs-backgrounds | animatedwebs | Fundo de vídeo em loop para hero ou seção |
| animatedwebs-style | animatedwebs | Estilo visual premium com tokens de cor e tipografia |
| animatedwebs-site | animatedwebs | Site ou landing page premium a partir de template |
| animatedwebs-gradients | animatedwebs | Gradiente WebGL animado como alternativa ao vídeo |
| animatedwebs-components | animatedwebs | Componentes animados (botões, textos, loaders, cards) |
| animatedwebs-design | animatedwebs | Uso do AnimatedWebs Design Studio a partir do Claude Code |

---

## 3. Engenharia de backend

Origem: plugin `backend-design`

| Skill | Origem | Para que serve |
|---|---|---|
| audit | backend-design | Audita um componente existente (endpoint, worker, cron etc.) |
| design | backend-design | Desenha um componente de backend antes de escrever código |
| hunt-n-plus-one | backend-design | Procura padrões de N+1 e propõe correções |
| explain-this-query | backend-design | Analisa uma query SQL ou ORM antes de subir |
| review-migration | backend-design | Revisa migração com foco em locks e irreversibilidade |
| testing-with-discernment | backend-design | Decide o que vale testar, sem perseguir cobertura |
| query-discipline | backend-design | Evita N+1, índices faltando e paginação ruim |
| idempotency-and-side-effects | backend-design | Garante idempotência e outbox em operações com efeitos |
| data-modeling-discipline | backend-design | Coloca invariantes no schema antes da migração |
| think-before-coding | backend-design | Fluxo de 6 passos antes de escrever código de backend |
| migration-safety | backend-design | Detecta padrões que travam produção em migrações |
| auth-and-authorization | backend-design | Separa autenticação de autorização e trata tokens |
| performance-and-scaling | backend-design | Define a carga-alvo antes de otimizar ou escalar |
| observability-by-default | backend-design | Logs estruturados, métricas RED, trace IDs e healthchecks |
| error-handling-as-design | backend-design | Trata o caminho de erro como parte do contrato |
| debugging-discipline | backend-design | Método de investigação para problemas em produção |
| boring-by-default | backend-design | Defende a complexidade antes de adotar tecnologia nova |
| security-discipline | backend-design | Checklist de segurança em cada mudança (IDOR, injeção, segredos) |

---

## 4. Segurança

Origem: plugin `claude-security`

| Skill | Origem | Para que serve |
|---|---|---|
| claude-security | claude-security | Escaneia código, mudanças ou SARIF e sugere patches |
| attack-surface-analysis | claude-security | Análise de superfície de ataque em três etapas |
| threat-model | claude-security | Modelagem de ameaças |
| hosted | claude-security | Consulta achados do Claude Security hospedado |
| ci-review | claude-security | Revisão de segurança em CI |
| install-cli | claude-security | Instala a CLI do Claude Security |

---

## 5. Revisão, arquitetura e documentação

Origem: plugin `engineering`

| Skill | Origem | Para que serve |
|---|---|---|
| deploy-checklist | engineering | Checklist de verificação antes de publicar |
| tech-debt | engineering | Identifica e prioriza dívida técnica |
| incident-response | engineering | Fluxo de resposta a incidente e postmortem |
| standup | engineering | Gera atualização de standup a partir da atividade |
| system-design | engineering | Desenho de sistemas, serviços e arquiteturas |
| debug | engineering | Sessão estruturada de depuração |
| testing-strategy | engineering | Estratégia e plano de testes |
| architecture | engineering | Registro de decisão de arquitetura (ADR) |
| documentation | engineering | Escrita de docs, READMEs e runbooks |
| code-review | engineering | Revisão de código por segurança, performance e corretude |

---

## 6. Design e UX

Origem: plugins `ui-design-review`, `website-design`, `design`, `vectorlab-ux-skills`, `superdesign` e `website-design`/`frontend-design`

| Skill | Origem | Para que serve |
|---|---|---|
| review | ui-design-review | Revisa tela, página ou fluxo e lista o que corrigir |
| polish | ui-design-review | Corrige problemas de UI no estilo do produto e confere |
| compare | ui-design-review | Compara uma tela com a forma como outros produtos resolvem |
| ui-compare | ui-design-review | Análise competitiva de UI (onboarding, checkout etc.) |
| ui-polish | ui-design-review | Ajustes finos de espaçamento, contraste e estados |
| ui-review | ui-design-review | Crítica de UI como um designer de produto sênior |
| review-page | website-design | Revisa site ou landing page e lista correções |
| web-review | website-design | Revisão de site (mensagem, hierarquia, acessibilidade) |
| design-system | website-design | Escolhe direção de design e escreve um DESIGN.md |
| web-design-system | website-design | Sistema de design para site, com cores, tipografia e componentes |
| landing-page | website-design | Cria landing page com aparência de produto real |
| frontend-design | website-design | Design visual intencional para UI nova ou existente |
| design-critique | design | Feedback estruturado de usabilidade e hierarquia |
| accessibility-review | design | Auditoria de acessibilidade WCAG 2.1 AA |
| design-handoff | design | Especificação para desenvolvedores a partir do design |
| design-system | design | Audita e documenta o design system |
| research-synthesis | design | Sintetiza pesquisa com usuários em temas e recomendações |
| user-research | design | Planeja e conduz pesquisa com usuários |
| ux-copy | design | Escreve microcopy, mensagens de erro e CTAs |
| superdesign | superdesign | Design de UI, apresentações e gráficos no canvas Superdesign |
| ux-audit | vectorlab-ux-skills | Audita a UI contra as skills de UX instaladas |
| spacing | vectorlab-ux-skills | Alinhamento óptico e ritmo de espaçamento 4/8pt |
| typography | vectorlab-ux-skills | Escalas tipográficas e pareamento de altura de linha |
| colour-palette | vectorlab-ux-skills | Distribuição de cor 60-30-10 e elevação |
| anti-slop | vectorlab-ux-skills | Remove glassmorphism, CTAs arco-íris e ruído visual |
| viewports | vectorlab-ux-skills | Layouts utilizáveis de 375px a 1280px |
| page-patterns | vectorlab-ux-skills | Escolhe um padrão de página antes de construir |
| surfaces | vectorlab-ux-skills | Escolhe entre edição inline, painel lateral ou página |
| forms | vectorlab-ux-skills | Validação, formulários e envio |
| keyboard | vectorlab-ux-skills | Acesso total por teclado e foco em overlays |
| icon-buttons | vectorlab-ux-skills | Botões só de ícone com tooltip e atalho |
| defaults | vectorlab-ux-skills | Valores padrão inteligentes e rascunhos |
| verbs | vectorlab-ux-skills | Rótulos de botão com verbo no início |
| errors | vectorlab-ux-skills | Mensagens de erro que orientam a recuperação |
| labels | vectorlab-ux-skills | Rótulos visíveis em todos os campos |
| loaders | vectorlab-ux-skills | Escolhe spinner ou skeleton pela duração |
| empty-states | vectorlab-ux-skills | Estados vazios e de busca sem resultado |
| motion | vectorlab-ux-skills | Tokens de duração, easing e propriedades animáveis |
| transitions | vectorlab-ux-skills | Entrada e saída de overlays e listas |
| reduced-motion | vectorlab-ux-skills | Respeita prefers-reduced-motion |
| setup-ui-ux-skills | vectorlab-ux-skills | Configura as skills de UI e UX |

---

## 7. Processo de desenvolvimento

Origem: plugin `superpowers`

| Skill | Origem | Para que serve |
|---|---|---|
| brainstorming | superpowers | Exploração de ideia antes de qualquer trabalho criativo |
| writing-plans | superpowers | Transforma requisitos em plano de passos |
| executing-plans | superpowers | Executa um plano na própria sessão |
| subagent-driven-development | superpowers | Executa planos com subagentes em tarefas independentes |
| dispatching-parallel-agents | superpowers | Distribui tarefas independentes em paralelo |
| test-driven-development | superpowers | Escreve o teste antes da implementação |
| systematic-debugging | superpowers | Depuração sistemática antes de propor correção |
| verification-before-completion | superpowers | Exige evidência antes de declarar algo concluído |
| requesting-code-review | superpowers | Prepara e pede revisão de código |
| receiving-code-review | superpowers | Trata feedback de revisão com rigor técnico |
| finishing-a-development-branch | superpowers | Decide como integrar o trabalho de uma branch |
| using-git-worktrees | superpowers | Cria workspace isolado com git worktree |
| writing-skills | superpowers | Cria e verifica novas skills |
| using-superpowers | superpowers | Como encontrar e usar as skills no início da conversa |
| diagnosing-superpowers | superpowers | Diagnostica sessões em que o fluxo deu errado |

---

## 8. Skills adicionadas da lista de referência

Pastas em `skills/`. Cada item abaixo aponta para o repositório de origem.

| Pasta | Origem | Conteúdo |
|---|---|---|
| `skills/taste/` | [senlindesign/taste-skill](https://github.com/senlindesign/taste-skill) | Skill única (taste) |
| `skills/impeccable/` | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | Skill impeccable (versão `.claude`) |
| `skills/emil-kowalski/` | [emilkowalski/skill](https://github.com/emilkowalski/skill) | Todas as skills de animação e design de Emil Kowalski |
| `skills/ui-ux-pro-max/` | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | Conjunto UI UX Pro Max (6 skills) |
| `skills/awesome-design/` | [bergside/awesome-design-skills](https://github.com/bergside/awesome-design-skills) | Coleção de estilos de design (cerca de 30 skills) |
| `skills/frontend-design/` | [anthropics/skills](https://github.com/anthropics/skills) | Frontend Design, da Anthropic |
| `skills/playwright/` | [lackeyjb/playwright-skill](https://github.com/lackeyjb/playwright-skill) | Automação de navegador com Playwright |
| `skills/stitch/` | [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | Skills do Google Stitch (design e build) |
| `skills/diagram-design/` | [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | Diagramas editoriais |
| `skills/astryx/` | [meta/astryx](https://github.com/meta/astryx) | Skill do design system Astryx, da Meta |
| `skills/caveman/` | [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | Modo de resposta curta e direta (fala "tipo homem das cavernas", menos tokens) |

---

## 9. Skills de outros repositórios

| Pasta | Origem | Conteúdo |
|---|---|---|
| `skills/unslop/` | [heydamir/unslop](https://github.com/heydamir/unslop) | Skill unslop, com agentes, referências e scripts |
| `skills/find-skills/` | [vercel-labs/skills](https://github.com/vercel-labs/skills) | Skill para encontrar e instalar outras skills |
| `skills/taste-leonxlnx/` | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | Outra versão do taste (`design-taste-frontend`), com scripts de gate, assets e referências. Diferente de `skills/taste/` |
| `skills/superpowers/` | [obra/superpowers](https://github.com/obra/superpowers) | 15 skills de processo de desenvolvimento (a seção 7 deste arquivo lista todas) |

Já existentes e idênticas à origem: `skills/impeccable/` ([pbakaus/impeccable](https://github.com/pbakaus/impeccable)).

Não copiei as skills `pr-labeling` e `triage` do `vercel-labs/skills`, que ficam em pastas `.automations`. Se quiser, adiciono.

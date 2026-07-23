Organização do GitLab — Projeto Capstone Prometheus V2
Objetivo: mapear os entregáveis definidos no documento do Capstone para uma estrutura concreta de repositório e Wiki no GitLab, de forma que cada entregável tenha um lugar único e rastreável.

1. Entregáveis identificados no documento do Capstone
Entregável (fonte: slides do Capstone)
Conteúdo esperado
Proposta Inicial

Resumo de 1-2 páginas com lacunas detectadas e soluções

Documento de Design de Arquitetura

Mockups, wireframes, diagramas UML/C4, análise de decisões

Análise de Trade-offs

Prós e contras da arquitetura selecionada

Cronograma de Implementação

Marcos principais e estratégias de gestão de riscos

Apresentações Parciais

Validação de progresso

Apresentação Final

Resumo do projeto, decisões tomadas, desafios enfrentados

Implementação Referencial (opcional)

Estrutura básica de código e repositório Git

Regra geral: código vive no repositório; toda documentação vive na Wiki (conforme definido pelo grupo). O repositório referencia a Wiki, e a Wiki referencia os diagramas versionados no repositório quando fizer sentido.

2. Estrutura do repositório

Copy
prometheus-v2-capstone/
├── README.md                        → aponta para a Wiki, explica como rodar o projeto
├── CONTRIBUTING.md                  → convenção de commits, branches, MRs
├── .gitlab/
│   ├── issue_templates/
│   │   ├── entregavel.md            → checklist de um entregável do Capstone
│   │   ├── decisao-arquitetural.md  → template de ADR (ver seção 4)
│   │   └── risco.md                 → registro de risco técnico
│   └── merge_request_templates/
│       └── default.md
├── docs/                            → FONTES dos artefatos que também são publicados na Wiki
│   ├── diagrams/
│   │   ├── c4-context.mmd           → C4 Nível 1
│   │   ├── c4-container.mmd         → C4 Nível 2
│   │   └── c4-component-*.mmd       → C4 Nível 3 (se houver, por módulo)
│   ├── adr/                         → Architecture Decision Records
│   │   ├── 0000-template.md
│   │   ├── 0001-monolito-modular-vs-microsservicos.md
│   │   └── 0002-sincronizacao-assincrona-com-gra.md
│   └── mockups/                     → wireframes, telas dos portais
├── src/                             → implementação referencial (opcional)
│   ├── users-api/
│   ├── courses-api/
│   ├── content-api/
│   ├── grades-api/
│   ├── videos-api/
│   └── portal-web/
└── .gitignore
Por que manter fontes dos diagramas em docs/diagrams/ mesmo se a Wiki é o destino final? Diagramas em texto (Mermaid/PlantUML) só ficam sob controle de versão real (diff, histórico, revisão em Merge Request) se estiverem no repositório. A Wiki do GitLab é, por padrão, outro repositório Git — então o fluxo recomendado é: editar/revisar o diagrama via MR no repo principal (ou direto no repo da Wiki, ver seção 5) → publicar/colar o resultado renderizado na página da Wiki correspondente.

3. Estrutura da Wiki (toda a documentação)
O GitLab permite hierarquia de páginas usando / no título. Sidebar sugerida:


Copy
Home
├── 01-Requisitos
│   ├── Analise-de-Lacunas
│   ├── Requisitos-Funcionais        (RF01–RF12)
│   ├── Requisitos-Nao-Funcionais    (RNF01–RNF05)
│   └── Priorizacao
├── 02-Arquitetura
│   ├── Visao-Geral                  (estilo escolhido + justificativa)
│   ├── Diagramas-C4
│   │   ├── Nivel-1-Contexto
│   │   └── Nivel-2-Conteineres
│   ├── Decisoes-Arquitetura-vs-Design   (índice dos ADRs + tabela comparativa)
│   └── Atributos-de-Qualidade
├── 03-Trade-offs
├── 04-Cronograma-e-Riscos
├── 05-Apresentacoes
│   ├── Apresentacao-Parcial-1
│   └── Apresentacao-Final
└── 07-Implementacao-Referencial     (link para /src no repo)
Home deve ser um índice curto com link para cada seção — não duplicar conteúdo nela.

Mapeamento direto Entregável → Página da Wiki:

Entregável do Capstone
Página da Wiki
Proposta Inicial

01-Requisitos/Analise-de-Lacunas

Documento de Design de Arquitetura

02-Arquitetura/Visao-Geral + Diagramas-C4/* + mockups linkados

Análise de Trade-offs

03-Trade-offs

Cronograma + gestão de riscos

04-Cronograma-e-Riscos

Apresentações Parciais/Final

05-Apresentacoes/* (slides anexados ou linkados

4. Wiki como repositório Git separado — fluxo de revisão
A Wiki do GitLab pode ser clonada como um repositório Git próprio: git clone <repo>.wiki.git

Recomendação para o grupo:

Escrever/editar páginas grandes localmente (Markdown) e dar git push no repo da Wiki — fica com histórico de commits como qualquer código.

Para decisões importantes, abrir um Merge Request no repositório principal apontando a mudança nos diagramas-fonte (docs/diagrams, docs/adr) — assim a revisão em equipe acontece via MR (com comentários, aprovação), e só depois copia-se o conteúdo final para a Wiki.

Evitar editar direto pela interface web da Wiki para conteúdo extenso — usar para ajustes pequenos.

5. Issues, Milestones e Labels (gestão do projeto no GitLab)
Milestones — um por entregável/prazo do cronograma:

Proposta Inicial

Lab2 - Atividade 1

Lab2 - Atividade 2

Documento de Arquitetura

Apresentação Parcial

Apresentação Final

Labels sugeridas (com escopo :: para agrupar no board):

tipo::requisito, tipo::arquitetura, tipo::design, tipo::risco, tipo::documentacao

status::a-fazer, status::em-andamento, status::em-revisao, status::concluido

modulo::users-api, modulo::grades-api, modulo::content-api, modulo::videos-api, modulo::courses-api, modulo::portal

Prática recomendada: cada RF/RNF do documento vira uma Issue (com label tipo::requisito), linkada à página da Wiki correspondente e ao milestone da fase em que será tratado. Cada risco identificado no Bloco 6 da aula vira uma Issue com tipo::risco, referenciando a página 04-Cronograma-e-Riscos.

Um Board (Issues → Boards) organizado pelas labels status::* dá visão de Kanban do progresso, útil para as Apresentações Parciais.


Baseado em -> https://otavianosilverio.gitbook.io/arquitetura-de-software-2-capstone

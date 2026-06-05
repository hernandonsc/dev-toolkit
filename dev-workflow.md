


Brainstorming e Grill Me (4:13 - 22:42): Utiliza a skill customizada Grill Me para interagir com o modelo de linguagem (LLM). O objetivo é refinar requisitos vagos através de perguntas socráticas, forçando o modelo a explorar a base de código (explore phase) e garantir que o domain expert (humano) e o desenvolvedor (AI) compartilhem a mesma linguagem ubíqua (Domain-Driven Design).

Atualização da Linguagem Ubíqua (23:08 - 24:02): O LLM é instruído a atualizar um arquivo de documentação de terminologia técnica para garantir que conceitos como ghost entities, materialize e materialization cascade sejam consistentes em todo o contexto do projeto.

Quebra em Issues no GitHub (29:32 - 31:00): O PRD é decomposto em GitHub Issues granulares, cada uma com critérios de aceitação e dependências bloqueantes. Isso permite que o sistema gerencie o trabalho de forma sequencial e controlada.

FK (Away From Keyboard) com Ralph Loop (32:51 - 33:40): Pocock utiliza um script automatizado (pnpm ralph) que executa um agente autônomo dentro de um contêiner Docker. O agente consome as issues do GitHub, realiza commits, executa testes (TDD) e aplica patches no repositório local sem intervenção humana.

QA e Feedback Loop (34:48 - 41:40): Após a implementação inicial, o autor executa uma nova rodada de QA. Ao identificar erros (como React minified errors ou comportamentos inesperados), ele utiliza uma ferramenta de feedback para criar novas issues, que são automaticamente inseridas no backlog para que o ciclo de implementação retome as correções.


---

Instalação e Preparação (2:23 - 7:15):

Instale o gerenciador de pacotes UV.
Instale o Specify (CLI do Spec-kit).
Inicialize o projeto na pasta desejada com o comando specify init . e integre com o agente de sua preferência (ex: Cursor).
Definição da Constituição (8:45 - 10:51):

Execute spec kit constitution para definir as regras globais, princípios e diretrizes arquiteturais do projeto. Este passo cria a "memória" que regerá todo o desenvolvimento.
Especificação do Projeto (11:21 - 13:27):

Utilize o comando specify para descrever o que será construído, o problema que resolve e os critérios de aceite. O Spec-kit criará automaticamente uma pasta specs e uma nova branch no Git para essa funcionalidade.
Planejamento (14:32 - 16:47):

Execute spec kit plan para definir a stack tecnológica (React, bibliotecas, padrões), arquitetura e o caminho de implementação baseando-se na especificação anterior.
Geração de Tarefas (17:58 - 19:39):

Use spec kit tasks para que a IA divida o plano em tarefas menores, organizadas em fases (setup, funcionalidades, histórias de usuário), facilitando a implementação gradual.
Implementação (19:56 - 21:23):

Execute spec kit implement para que o agente escreva o código. A recomendação é implementar fase a fase (ex: implement fase 1) para garantir a qualidade, revisar o código e facilitar correções.
Finalização:

Após a conclusão, o código estará organizado seguindo o padrão definido. Você pode abrir um Pull Request, fazer o merge na main e iniciar novas funcionalidades repetindo o fluxo (a partir da etapa de especificação).

---

This video details Superboard, an autonomous pipeline system built by Eric Tech using Claude Code to manage software development tasks via a GitHub project board. The system automates the lifecycle of features from creation to deployment.

Core Workflow & Architecture:

The Pipeline: The system follows a structured column flow: Ready → Building → QA → Review → Done (3:47).
Roles: It utilizes specialized agents for different stages:
Builder: Executes the task based on the ticket.
QA: Validates the build against acceptance criteria.
Reviewer: Final check before merging to the develop branch (2:57).
Orchestrator: A central mechanism that assigns tasks to the appropriate agent based on the ticket's current column (3:00-3:18).
Revision Loops: If a build fails QA or review, the agent does not force the ship; it provides feedback and moves the ticket back to the builder for up to three iterations (0:13, 14:46).
Setup & Execution Process:

Installation: Download the skills (Superboard, Super Build, Super QA, Super Review) from the Skool community and install them using Claude Code (2:05-2:40).
Onboarding: Use the /board command to initialize the project, which automatically creates the necessary GitHub columns and configuration (4:32-6:24).
Ticket Linting: Run the superboard lint command before starting. This ensures that every ticket in the "Ready" column has well-defined acceptance criteria, preventing the agents from getting stuck or hallucinating due to vague requirements (7:49-10:41).
Dispatch: The entire pipeline can be triggered remotely via Telegram, allowing the user to "dispatch" runs without opening the terminal (11:18-11:43).
Handling Blockers:

If a ticket hits a "hard" gate, such as requiring production secrets (e.g., Stripe keys) or failing three consecutive revision loops, the system automatically moves it to a Blocked column for human intervention (6:59, 12:08, 15:39).
The system logs all iteration history and pull request details within the GitHub issue, ensuring full traceability of why a feature passed or where it got stuck (13:36, 16:35).


How do I start the superboard setup?
Where are the project skills stored?
Can I trigger runs via messages?
give me more details to replicate the exact system with the names, tools and technical details that he said
To replicate the Superboard autonomous pipeline system created by Eric Tech, you need to integrate Claude Code with GitHub Projects. Below are the specific technical components and the setup workflow he outlined.

Core System Architecture
The Orchestrator: The central logic that manages the state machine of your tickets. It moves issues between columns and dispatches specific agent skills based on the column's status (2:57).
Agent Skills: The system relies on four primary modular skills that you install into your .claude/skills directory:
superboard: The root skill for project management and pipeline orchestration.
super-build: Tasked with code execution and feature implementation.
super-qa: Validates code against the defined acceptance criteria.
super-review: Performs final code quality checks and manages merge requests (2:54).
Replication Workflow
Installation: Download the official skill bundle from the creator's Skool community. Use Claude Code to install these locally by dragging the zip file into the session and running an installation command to commit them to your repository (2:05 - 2:40).
Onboarding: In a new Claude Code session, run the /board command. This triggers the superboard onboarding process, which:
Analyzes your repository.
Creates or configures a dedicated GitHub Project board with mandatory columns: Ready, Building, QA, Review, Done, Blocked, and Skipped (4:32 - 6:40).
Sets your base target branch (e.g., develop) for automated merges (6:05).
Ticket Linting: Before dispatching, run superboard lint. This command scans your Ready column to ensure every ticket has clear, measurable Acceptance Criteria (AC). If AC is missing, it will suggest improvements to prevent agent hallucination or stagnation (7:49 - 10:41).
Autonomous Dispatch: Use the superboard run command (or trigger it via Telegram integration) to start the headless agent loop. The system iterates through tickets until they reach the Done column or hit a defined gate (e.g., max 3 revisions or manual verification requirements for secrets/APIs) (11:18 - 14:46).
Technical Tips for Success
Gatekeeping: If the system gets stuck, identify the bottleneck column (e.g., QA failing consistently). The creator suggests adding new columns (like a UX column) or specialized skills to handle specific validation tasks (17:22).
Traceability: The system leaves detailed logs and iteration history directly within the GitHub Issue comments, which is vital for reviewing why a build was successful or why it moved to the Blocked column (13:36, 16:50).
Flexibility: You can extend this to any agentic workflow beyond software, such as content creation or data processing, by repurposing the orchestrator to trigger different task-specific skills (19:12).
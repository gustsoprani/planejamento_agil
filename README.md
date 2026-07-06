Planejamento Ágil Inicial - MonitoraLEDS

Nome do Projeto e Descrição do Problema: MonitoraLEDS --> Gestão descentralizada que causa falta de visibilidade em tempo real sobre o progresso de projetos, bolsistas e prazos do laboratório

Objetivo da Primeira Entrega ou Sprint: Validar a arquitetura base e entregar o fluxo de autenticação junto com a tela de listagem de projetos ativos

Definição dos Papéis da Equipe: PO -> Coordenador do LEDS; Scrum Master -> Bolsista Líder; Time de desenvolvimento -> 3 Bolsistas do laboratório

Backlog Inicial:
Issue 01: Configuração do ambiente de desenvolvimento e CI/CD inicial
Issue 02: Criação do fluxo de autenticação de usuários via ID
Issue 03: Modelagem e criação do banco de dados para Projetos e Bolsistas
Issue 04: Desenvolvimento da interface web da tela de Listagem de Projetos
Issue 05: Desenvolvimento de uma API para retorno dos dados dos projetos

Critérios de Aceite:
Issue 02: 1. Permitir login com e-mail institucional; 2. Criptografar senhas no banco; 3. Exibir erro para credenciais inválidas
Issue 04: 1. Exibir todos os projetos ativos retornados pela API; 2. Layout ser responsivo tanto pra diferentes telas; 3. Funcionar filtro por barra de busca
Issue 05: 1. Retornar JSON com dados dos projetos ativos; 2. Tempo de resposta menor que 200ms; 3. Bloquear requisições não autenticadas

Proposta de Quadro Kanban e Limite de WIP
Colunas do Quadro: Backlog | To Do | In Progress | Code Review | Done
Limite de WIP: Máximo de 3 tarefas em "In Progress" e máximo de 2 tarefas em "Code Review"

Estratégia de Git Flow Adaptado
Branch principal: "main" (código estável em produção)
Branch de desenvolvimento: "develop" (integração de novas funcionalidades)
Padrão para branches: "feature/nome-da-issue", "bugfix/nome-da-issue" ou "hotfix/descricao-urgente"
Regra para pull requests: Revisão e aprovação obrigatória por pelo menos 1 outro desenvolvedor e testes automatizados da pipeline passando sem erros

Definition of Done do Projeto: Código revisado e aprovado via Pull Request, todos os critérios de aceite da issue validados, build passando com sucesso no ambiente de testes e documentação atualizada

Principais Riscos ou Gargalos Previstos: Curva de aprendizado dos novos bolsistas

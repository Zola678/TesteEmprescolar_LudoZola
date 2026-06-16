Sistema de Gestão de Inventário Escolar (EmpreEscolar)

  Autor
  Zola Domingos - Arquiteto de Soluções e Desenvolvedor Principal

  1. Introdução e Contextualização
  Este projeto visa resolver as deficiências na gestão de materiais pedagógicos em instituições
  de ensino. Atualmente, o uso de registos manuais compromete a eficiência administrativa,
  dificultando o rastreio de itens e o cumprimento de prazos de devolução. O EmpreEscolar digitaliza
  este processo, oferecendo uma visão centralizada e precisa do inventário.

  2. Objectivos do Projecto
   * Controle de Posse: Identificar em tempo real qual aluno ou professor está em posse de
     determinado material.
   * Gestão de Prazos: Monitorar datas de empréstimo e devolução, alertando sobre itens em
     atraso.
   * Disponibilidade: Consultar instantaneamente quais materiais estão prontos para novo
     empréstimo.
   * Integridade: Reduzir perdas e danos através de um histórico de utilização detalhado.

  3. Estrutura da Solução
  A solução será implementada como uma Aplicação Web Responsiva.

  Justificativa da Arquitetura:
   * Acessibilidade: Permite o uso em computadores de secretária para tarefas administrativas e
     em dispositivos móveis para operações de campo (ex: consulta rápida no depósito).
   * Manutenção: Facilita a atualização do sistema sem necessidade de instalações individuais
     em cada máquina da escola.
   * Escalabilidade: Os dados são centralizados num servidor, garantindo segurança e
     sincronização entre todos os utilizadores.

  4. Stack Tecnológica
  A escolha das ferramentas baseia-se na estabilidade e na rapidez de resposta do sistema.

  ┌─────────────┬──────────────┬─────────────────────────────────────────────────────┐
  │ Camada      │ Tecnologia   │ Justificativa                                       │
  ├─────────────┼──────────────┼─────────────────────────────────────────────────────┤
  │ Frontend    │ React.js     │ Construção de uma interface dinâmica que otimiza a  │
  │             │              │ experiência do usuário.                             │
  │ Backend     │ Node.js      │ Garantia de um código robusto, tipado e de alta     │
  │             │ (TypeScript) │ performance.                                        │
  │ Banco de    │ PostgreSQL   │ Segurança na persistência de dados e suporte a      │
  │ Dados       │              │ relações complexas.                                 │
  │ Estilização │ Tailwind CSS │ Agilidade na criação de um design limpo e adaptável │
  │             │              │ a diferentes ecrãs.                                 │
  └─────────────┴──────────────┴─────────────────────────────────────────────────────┘

  5. Lógica de Funcionamento e Requisitos
  O sistema está estruturado em três módulos fundamentais:

   * Módulo de Inventário: Cadastro de materiais com identificadores únicos, permitindo a
     gestão por categorias e estados de conservação.
   * Motor de Transações: Lógica que processa a saída e entrada de materiais, validando a
     identidade do requisitante e os prazos estabelecidos.
   * Painel Analítico: Dashboard para a direção escolar com indicadores de materiais em atraso,
     itens mais solicitados e inventário disponível.

  6. Colaboradores
   * Zola Domingos: Arquitetura, Planeamento e Desenvolvimento Lead.
   * Ludovina Quinguaia: Monitoramento do projecto e desenvolvimento das minhas habilidades.

  Documentação de Projecto - Junho de 2026

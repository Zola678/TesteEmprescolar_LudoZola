    1 # Sistema de Gestão de Inventário Escolar (EmpreEscolar)
    2
    3 ### Autor
    4 **Zola Domingos** - Arquiteto de Soluções e Desenvolvedor Principal
    5
    6
    7
    8 ## 1. Introdução e Contextualização
    9 Este projeto visa resolver as deficiências na gestão de materiais pedagógicos em
      instituições de ensino. Atualmente, o uso de registos manuais compromete a eficiência
      administrativa, dificultando o rastreio de itens e o cumprimento de prazos de devolução.
      O **EmpreEscolar** digitaliza este processo, oferecendo uma visão centralizada e precisa
      do inventário.
   10
   11 ## 2. Objectivos do Projecto
   12 *   **Controle de Posse:** Identificar em tempo real qual aluno ou professor está em
      posse de determinado material.
   13 *   **Gestão de Prazos:** Monitorar datas de empréstimo e devolução, alertando sobre
      itens em atraso.
   14 *   **Disponibilidade:** Consultar instantaneamente quais materiais estão prontos para
      novo empréstimo.
   15 *   **Integridade:** Reduzir perdas e danos através de um histórico de utilização
      detalhado.
   16
   17 ## 3. Estrutura da Solução
   18 A solução será implementada como uma **Aplicação Web Responsiva**.
   19
   20 **Justificativa da Arquitetura:**
   21 *   **Acessibilidade:** Permite o uso em computadores de secretária para tarefas
      administrativas e em dispositivos móveis para operações de campo.
   22 *   **Manutenção:** Facilita a atualização do sistema de forma centralizada.
   23 *   **Escalabilidade:** Dados sincronizados em nuvem, garantindo segurança para todos os
      utilizadores.
   24
   25 ## 4. Stack Tecnológica
   26
   27 | Camada | Tecnologia | Justificativa |
   28 | :--- | :--- | :--- |
   29 | **Frontend** | React.js | Construção de uma interface dinâmica que otimiza a
      experiência do usuário. |
   30 | **Backend** | Node.js (TypeScript) | Garantia de um código robusto, tipado e de alta
      performance. |
   31 | **Banco de Dados** | PostgreSQL | Segurança na persistência de dados e suporte a
      relações complexas. |
   32 | **Estilização** | Tailwind CSS | Agilidade na criação de um design limpo e adaptável a
      diferentes ecrãs. |
   33
   34 ## 5. Lógica de Funcionamento e Requisitos
   35 O sistema está estruturado em três módulos fundamentais:
   36
   37 *   **Módulo de Inventário:** Cadastro de materiais com identificadores únicos,
      permitindo a gestão por categorias e estados de conservação.
   38 *   **Motor de Transações:** Lógica que processa a saída e entrada de materiais,
      validando a identidade do requisitante e prazos.
   39 *   **Painel Analítico:** Dashboard para a direção escolar com indicadores de materiais
      em atraso e disponibilidade.
   40
   41 ## 6. Colaboradores
   42 *   **Zola Domingos:** Arquitetura, Planeamento e Desenvolvimento Lead.
   43 *   **Ludovina Quinguaia:** Monitoramento do projecto e desenvolvimento das minhas
      habilidades.
   44
   45 ---
   46 *Documentação de Projecto - Junho de 2026*

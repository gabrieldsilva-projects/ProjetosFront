# TaskFlow — Gerenciador de Tarefas

## 1. Visão geral

O **TaskFlow** é um projeto próprio de aplicação web para gerenciamento de tarefas, desenvolvido exclusivamente no **Front-End**.

A proposta é criar uma interface na qual o usuário possa cadastrar, visualizar, organizar, editar e excluir tarefas, além de acompanhar o andamento das atividades.

Este documento apresenta o levantamento inicial de requisitos do projeto. Como o escopo contempla somente o Front-End, os dados poderão ser simulados ou armazenados localmente no navegador durante o desenvolvimento. Não haverá servidor, API ou banco de dados remoto nesta versão.

## 2. Definição do problema

Muitas pessoas têm dificuldade para organizar atividades, acompanhar tarefas pendentes e controlar prazos. Essas informações costumam ficar espalhadas entre anotações, planilhas e diferentes aplicativos, o que pode dificultar o acompanhamento das responsabilidades.

O TaskFlow pretende oferecer uma interface centralizada e simples para organizar tarefas, permitindo que o usuário acompanhe suas atividades em um único ambiente.

## 3. Objetivo do projeto

Desenvolver a interface Front-End de um sistema web para gerenciamento de tarefas, permitindo criar, visualizar, editar, excluir, filtrar e alterar o status das atividades.

## 4. Público-alvo

A aplicação será direcionada a:

- **Estudantes:** para organizar estudos, trabalhos e atividades acadêmicas.
- **Profissionais:** para acompanhar demandas e responsabilidades profissionais.
- **Usuários em geral:** para organizar atividades e compromissos pessoais.

## 5. Escopo do projeto

### 5.1. Dentro do escopo inicial

- Construção das telas e componentes da aplicação.
- Exibição de uma lista de tarefas.
- Cadastro de tarefas por meio de formulário.
- Edição e exclusão de tarefas na interface.
- Definição de prioridade.
- Definição de data de vencimento.
- Alteração do status da tarefa.
- Filtro de tarefas por status.
- Exibição de indicadores ou resumo das tarefas.
- Layout responsivo para diferentes tamanhos de tela.
- Uso de dados fictícios e/ou armazenamento local no navegador para demonstrar as funcionalidades.

### 5.2. Fora do escopo inicial

- Desenvolvimento de Back-End.
- Criação ou integração com API.
- Banco de dados remoto.
- Cadastro real de usuários.
- Autenticação e autorização reais.
- Sincronização de tarefas entre dispositivos.
- Compartilhamento de tarefas entre usuários.
- Integração com Google Calendar.
- Notificações por SMS ou e-mail.
- Aplicativos nativos para Android e iOS.

> **Observação:** caso seja implementada uma tela de login apenas para demonstrar o fluxo visual, ela não representará autenticação real nem oferecerá proteção de contas.

## 6. Stakeholders

| Stakeholder | Participação / interesse |
|---|---|
| Idealizador do projeto | Define os objetivos, o escopo e as prioridades do produto. |
| Usuário | Utiliza a interface para organizar e acompanhar tarefas. |
| Desenvolvedor Front-End | Planeja e implementa telas, componentes, interações e responsividade. |

## 7. Requisitos funcionais

Requisitos funcionais descrevem os comportamentos que a interface deverá oferecer.

| Código | Descrição | Prioridade |
|---|---|---|
| RF001 | A aplicação deve exibir a lista de tarefas. | Alta |
| RF002 | A aplicação deve permitir cadastrar uma tarefa por meio de um formulário. | Alta |
| RF003 | A aplicação deve permitir visualizar os detalhes de uma tarefa. | Média |
| RF004 | A aplicação deve permitir editar uma tarefa. | Alta |
| RF005 | A aplicação deve permitir excluir uma tarefa. | Alta |
| RF006 | A aplicação deve permitir definir a prioridade de uma tarefa. | Média |
| RF007 | A aplicação deve permitir definir uma data de vencimento. | Média |
| RF008 | A aplicação deve permitir alterar o status de uma tarefa. | Alta |
| RF009 | A aplicação deve permitir filtrar tarefas por status. | Média |
| RF010 | A aplicação deve apresentar um resumo visual das tarefas por status. | Média |
| RF011 | A aplicação deve apresentar uma mensagem informativa quando não houver tarefas para exibir. | Média |

## 8. Requisitos não funcionais

Requisitos não funcionais descrevem características de qualidade e restrições da aplicação.

| Código | Descrição | Prioridade |
|---|---|---|
| RNF001 | A interface deve ser responsiva e adaptar-se a diferentes tamanhos de tela. | Alta |
| RNF002 | A aplicação deve funcionar nas versões atuais dos principais navegadores. | Média |
| RNF003 | A interface deve ser clara e intuitiva. | Alta |
| RNF004 | Os componentes visuais devem manter consistência de cores, espaçamentos e tipografia. | Média |
| RNF005 | As interações da interface devem apresentar feedback visual ao usuário. | Alta |
| RNF006 | O código Front-End deve ser organizado e reutilizável sempre que possível. | Média |

## 9. Regras de negócio

As regras de negócio definem condições que a aplicação deverá respeitar.

| Código | Regra |
|---|---|
| RN001 | Toda tarefa deve possuir um título. |
| RN002 | Toda tarefa deve possuir um status. |
| RN003 | Toda tarefa deve possuir uma prioridade. |
| RN004 | Uma tarefa concluída deve apresentar o status **Concluída**. |
| RN005 | O sistema não deve permitir o cadastro de uma tarefa sem título. |
| RN006 | A edição de uma tarefa deve atualizar as informações apresentadas na interface. |
| RN007 | A exclusão de uma tarefa deve removê-la da listagem apresentada. |

## 10. Dados principais de uma tarefa

A interface poderá trabalhar com os seguintes campos:

| Campo | Descrição | Obrigatório |
|---|---|---|
| ID | Identificador da tarefa, gerado pela aplicação. | Sim |
| Título | Nome ou resumo da tarefa. | Sim |
| Descrição | Detalhes adicionais da atividade. | Não |
| Prioridade | Nível de importância: baixa, média ou alta. | Sim |
| Status | Situação: pendente, em andamento ou concluída. | Sim |
| Data de vencimento | Prazo para conclusão da tarefa. | Não |
| Data de criação | Data em que a tarefa foi criada na aplicação. | Sim |

## 11. Critérios de aceitação

Critérios de aceitação ajudam a verificar se uma funcionalidade atende ao que foi especificado.

### RF002 — Cadastro de tarefas

- O usuário deve conseguir abrir o formulário de cadastro.
- O formulário deve permitir informar um título.
- O formulário pode permitir informar descrição, prioridade e data de vencimento.
- A interface deve indicar que o título é obrigatório.
- Ao confirmar um cadastro válido, a nova tarefa deve aparecer na listagem.

### RF008 — Alteração do status

- O usuário deve conseguir alterar o status de uma tarefa.
- A interface deve oferecer os status definidos para o projeto.
- Após a alteração, o status atualizado deve ser apresentado na tarefa.
- Os indicadores e filtros relacionados devem refletir a alteração.

### RF001 — Visualização de tarefas

- A aplicação deve apresentar as tarefas disponíveis nos dados utilizados pelo Front-End.
- Cada tarefa deve exibir suas informações principais.
- Quando não houver tarefas, a aplicação deve apresentar uma mensagem informativa.

## 12. Telas previstas para o MVP

1. **Dashboard:** resumo das tarefas e indicadores.
2. **Lista de tarefas:** visualização e filtragem das atividades.
3. **Cadastro de tarefa:** formulário para criar uma tarefa.
4. **Edição de tarefa:** formulário para atualizar uma tarefa.
5. **Detalhes da tarefa (opcional):** visualização das informações completas.

## 13. Armazenamento dos dados

Como o projeto será exclusivamente Front-End, há duas possibilidades para a primeira versão:

- **Dados fictícios (mock):** tarefas definidas no próprio projeto, úteis para desenvolver e demonstrar a interface.
- **Armazenamento local (`localStorage`):** permite manter os dados no navegador após atualizar ou fechar a página, no mesmo navegador e dispositivo.

O `localStorage` não substitui um Back-End ou banco de dados remoto. Os dados não serão sincronizados entre dispositivos ou usuários.

## 14. Tecnologias

As tecnologias serão definidas antes do desenvolvimento. A implementação deverá contemplar, no mínimo:

- HTML para estrutura.
- CSS para estilização e responsividade.
- JavaScript para interações e manipulação dos dados no navegador.

Frameworks ou bibliotecas poderão ser escolhidos posteriormente, conforme a necessidade do projeto.

## 15. Fora dos objetivos desta etapa

Este documento registra o levantamento inicial. Ainda será necessário detalhar os fluxos de interação, elaborar protótipos, definir a organização dos componentes, escolher as tecnologias e planejar os testes de interface.

## 16. Fluxo de trabalho sugerido

1. Levantamento e validação dos requisitos.
2. Especificação detalhada dos requisitos.
3. Modelagem dos fluxos de interação.
4. Prototipação das telas.
5. Definição da estrutura e das tecnologias Front-End.
6. Desenvolvimento da interface.
7. Implementação das interações e do armazenamento local, se adotado.
8. Testes de interface e responsividade.
9. Ajustes e publicação da aplicação.

## 17. Histórico do documento

| Versão | Data | Descrição |
|---|---|---|
| 1.0 | 27/11/2026 | Criação do levantamento inicial de requisitos. |
| 1.1 | 27/11/2026 | Adequação do escopo para projeto exclusivamente Front-End. |

---

**Status:** levantamento inicial — sujeito a revisão e validação.

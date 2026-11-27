# TaskFlow — Gerenciador de Tarefas

## 1. Visão geral

O **TaskFlow** é um projeto próprio de sistema web para gerenciamento de tarefas. A proposta é oferecer um ambiente centralizado no qual cada usuário possa cadastrar, organizar e acompanhar suas atividades.

Este documento apresenta o levantamento inicial de requisitos do projeto. Os requisitos descritos são uma proposta para a primeira versão (MVP) e poderão ser revisados conforme o desenvolvimento evoluir.

## 2. Definição do problema

Muitas pessoas têm dificuldade para organizar atividades, acompanhar tarefas pendentes e controlar prazos. Essas informações costumam ficar espalhadas entre anotações, planilhas e diferentes aplicativos, o que pode dificultar o acompanhamento das responsabilidades.

O TaskFlow pretende centralizar o gerenciamento dessas atividades em um único sistema, permitindo que o usuário acompanhe suas tarefas de maneira simples e organizada.

## 3. Objetivo do projeto

Desenvolver um sistema web que permita aos usuários cadastrar, visualizar, editar, excluir e organizar tarefas, acompanhar seus status e controlar suas datas de vencimento.

## 4. Público-alvo

O sistema será destinado a:

- **Estudantes:** para organizar estudos, trabalhos e atividades acadêmicas.
- **Profissionais:** para acompanhar demandas e responsabilidades profissionais.
- **Usuários em geral:** para organizar atividades e compromissos pessoais.

## 5. Escopo do projeto

### 5.1. Dentro do escopo inicial

- Cadastro de usuários.
- Login e autenticação.
- Cadastro de tarefas.
- Visualização de tarefas.
- Edição e exclusão de tarefas.
- Definição de prioridade.
- Definição de data de vencimento.
- Alteração do status da tarefa.
- Filtro de tarefas por status.
- Exibição somente das tarefas pertencentes ao usuário autenticado.

### 5.2. Fora do escopo inicial

- Aplicativos nativos para Android e iOS.
- Integração com Google Calendar.
- Compartilhamento de tarefas entre usuários.
- Notificações por SMS.
- Inteligência artificial para organização automática.
- Controle financeiro ou gestão de projetos complexos.

## 6. Stakeholders

| Stakeholder | Participação / interesse |
|---|---|
| Idealizador do projeto | Define os objetivos, o escopo e as prioridades do produto. |
| Usuário | Utiliza o sistema para gerenciar suas próprias tarefas. |
| Desenvolvedor | Analisa, implementa, testa e mantém o sistema. |

> Como este é um projeto próprio, o idealizador também pode assumir o papel de cliente e de analista de requisitos.

## 7. Requisitos funcionais

Requisitos funcionais descrevem os serviços e comportamentos que o sistema deverá oferecer.

| Código | Descrição | Prioridade |
|---|---|---|
| RF001 | O sistema deve permitir o cadastro de usuários. | Alta |
| RF002 | O sistema deve permitir que usuários cadastrados realizem login. | Alta |
| RF003 | O sistema deve permitir cadastrar tarefas. | Alta |
| RF004 | O sistema deve permitir visualizar as tarefas do usuário autenticado. | Alta |
| RF005 | O sistema deve permitir editar tarefas cadastradas. | Alta |
| RF006 | O sistema deve permitir excluir tarefas. | Média |
| RF007 | O sistema deve permitir definir a prioridade de uma tarefa. | Média |
| RF008 | O sistema deve permitir definir uma data de vencimento. | Média |
| RF009 | O sistema deve permitir alterar o status de uma tarefa. | Alta |
| RF010 | O sistema deve permitir filtrar tarefas por status. | Média |

## 8. Requisitos não funcionais

Requisitos não funcionais descrevem características de qualidade, segurança e restrições do sistema.

| Código | Descrição | Prioridade |
|---|---|---|
| RNF001 | A interface deve ser responsiva e adaptar-se a diferentes tamanhos de tela. | Alta |
| RNF002 | O sistema deve funcionar nas versões atuais dos principais navegadores. | Média |
| RNF003 | As senhas devem ser armazenadas utilizando mecanismo seguro de hash. | Alta |
| RNF004 | A interface deve ser clara e intuitiva. | Alta |
| RNF005 | As operações comuns devem apresentar bom desempenho em condições normais de uso. | Média |
| RNF006 | O sistema deve proteger os dados de cada usuário contra acesso por outros usuários. | Alta |

## 9. Regras de negócio

As regras de negócio definem condições que devem ser respeitadas pelo sistema.

| Código | Regra |
|---|---|
| RN001 | Toda tarefa deve possuir um título. |
| RN002 | Toda tarefa deve estar associada a um usuário. |
| RN003 | Toda tarefa deve possuir um status. |
| RN004 | Toda tarefa deve possuir uma prioridade. |
| RN005 | Uma tarefa marcada como concluída deve apresentar o status **Concluída**. |
| RN006 | Um usuário só pode visualizar e gerenciar as próprias tarefas. |
| RN007 | O sistema não deve permitir o cadastro de uma tarefa sem título. |

## 10. Dados principais de uma tarefa

A primeira versão poderá trabalhar com os seguintes campos:

| Campo | Descrição | Obrigatório |
|---|---|---|
| ID | Identificador único da tarefa. | Sim (gerado pelo sistema) |
| Título | Nome ou resumo da tarefa. | Sim |
| Descrição | Detalhes adicionais da atividade. | Não |
| Prioridade | Nível de importância: baixa, média ou alta. | Sim |
| Status | Situação: pendente, em andamento ou concluída. | Sim |
| Data de vencimento | Prazo para conclusão da tarefa. | Não |
| Data de criação | Momento em que a tarefa foi cadastrada. | Sim (gerado pelo sistema) |
| Usuário | Responsável pela tarefa. | Sim |

## 11. Critérios de aceitação

Critérios de aceitação ajudam a verificar se uma funcionalidade atende ao que foi especificado.

### RF003 — Cadastro de tarefas

- O usuário autenticado deve conseguir abrir o formulário de cadastro.
- O formulário deve permitir informar um título.
- O formulário pode permitir informar descrição, prioridade e data de vencimento.
- O sistema deve impedir o cadastro quando o título não for informado.
- Após o cadastro bem-sucedido, a tarefa deve aparecer na listagem do usuário.

### RF009 — Alteração do status

- O usuário deve conseguir alterar o status de uma tarefa própria.
- O sistema deve oferecer os status definidos para o projeto.
- Após a alteração, a situação atualizada deve ser apresentada na interface.

### RF004 — Visualização de tarefas

- O usuário autenticado deve visualizar suas tarefas cadastradas.
- O usuário não deve visualizar tarefas pertencentes a outras contas.
- Quando não houver tarefas cadastradas, o sistema deve apresentar uma mensagem informativa.

## 12. Telas previstas para o MVP

As telas abaixo representam uma proposta inicial de interface:

1. **Login:** autenticação do usuário.
2. **Cadastro de usuário:** criação de uma conta.
3. **Dashboard:** resumo e acesso às tarefas.
4. **Lista de tarefas:** visualização e filtragem das atividades.
5. **Cadastro/edição de tarefa:** formulário para criar ou atualizar uma tarefa.

## 13. Fora dos objetivos desta etapa

Este documento registra o levantamento inicial. Ainda será necessário detalhar e validar os requisitos, definir os fluxos de navegação, elaborar protótipos, escolher a arquitetura e as tecnologias e planejar os testes.

## 14. Fluxo de trabalho sugerido

1. Levantamento e validação dos requisitos.
2. Especificação detalhada dos requisitos.
3. Modelagem dos fluxos e casos de uso.
4. Prototipação das telas.
5. Definição da arquitetura e das tecnologias.
6. Desenvolvimento do MVP.
7. Testes e validação.
8. Ajustes e evolução do sistema.

## 15. Histórico do documento

| Versão | Data | Descrição |
|---|---|---|
| 1.0 | 27/11/2026 | Criação do levantamento inicial de requisitos. |

---

**Status:** levantamento inicial — sujeito a revisão e validação.

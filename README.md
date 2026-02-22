# Plataforma para Gestão do Ciclo de Auditoria e Conformidade Sanitária em Unidades Básicas de Saúde 🚀
Sistema inteligente para gestão, execução e acompanhamento de fiscalizações técnicas. Projetado para garantir conformidade legal, agilizar a comunicação entre fiscais e responsáveis técnicos, e assegurar a transparência no processo de correção de irregularidades.
---
## 📌 Visão Geral
A **Plataforma para Gestão do Ciclo de Auditoria e Conformidade Sanitária em Unidades Básicas de Saúde** é uma plataforma robusta desenvolvida para modernizar o fluxo de inspeções. Através de um sistema de checklist dinâmico e gestão de estados em tempo real, ele permite que fiscais detectem não conformidades e que os responsáveis técnicos (RT) enviem evidências de correção de forma estruturada.
---
## ⚙️ Requisitos Funcionais (RF)
### Autenticação e Usuários
- **RF01:** O sistema deve permitir o login de usuários com diferentes papéis (ADM, FISCAL, RT).
- **RF02:** O sistema deve exigir a alteração de senha no primeiro acesso.
- **RF03:** O sistema deve registrar logs de auditoria de autenticação (sucesso, falha, bloqueio).
- **RF04:** Admins devem poder gerenciar (CRUD) usuários e instituições.
### Gestão de Inspeções
- **RF05:** Admins devem poder agendar inspeções vinculando um Fiscal, um RT e uma Instituição.
- **RF06:** O Fiscal deve poder iniciar uma inspeção agendada.
- **RF07:** O sistema deve popular automaticamente o checklist padrão ao iniciar uma inspeção.
- **RF08:** O Fiscal deve poder marcar itens como: Conforme, Não Conforme ou Não Aplicável.
- **RF09:** Ao marcar um item como "Não Conforme", o Fiscal deve obrigatoriamente fornecer uma justificativa/devolutiva.
### Fluxo de Correção e Evidências
- **RF10:** O RT deve ser notificado e visualizar itens "Aguardando Correção".
- **RF11:** O RT deve enviar evidências de correção através de comentários e anexos (fotos/documentos).
- **RF12:** O envio de evidências pelo RT deve mover o status do item para "Em Análise".
- **RF13:** O Fiscal deve revisar a evidência e aprovar (tornando o item Conforme) ou rejeitar (retornando para o RT com nova justificativa).
### Dashboard e Notificações
- **RF14:** Apresentar dashboard com estatísticas de conformidade e inspeções futuras.
- **RF15:** Sistema de notificações em tempo real (via Socket.io) para atualizações críticas de status.
---
## 🛠️ Requisitos Não Funcionais (RNF)
- **RNF01:** **Segurança:** As senhas devem ser criptografadas com `bcrypt` e as sessões geridas via JWT (Stateless).
- **RNF02:** **Performance:** O backend deve ser construído sobre o framework `Fastify` para garantir baixa latência.
- **RNF03:** **Arquitetura:** O projeto deve seguir os princípios da `Clean Architecture` para facilitar a manutenção.
- **RNF04:** **Escalabilidade:** Utilização de `PostgreSQL` para persistência relacional e `Prisma` como ORM.
- **RNF05:** **Interface:** O frontend deve ser responsivo, utilizando `React`, `TailwindCSS` e `ShadcnUI` para uma experiência premium.
- **RNF06:** **Integridade:** O status da inspeção e dos itens deve ser controlado por uma máquina de estados rigorosa.
---
## 👥 Casos de Uso (UC)
| ID | Nome | Ator | Descrição |
| :--- | :--- | :--- | :--- |
| **UC01** | Gerenciar Instituições | Admin | Criar e editar dados das instituições de saúde. |
| **UC02** | Agendar Inspeção | Admin | Definir data, local e responsáveis por uma nova fiscalização. |
| **UC03** | Executar Checklist | Fiscal | Realizar a vistoria in loco e preencher o status dos itens. |
| **UC04** | Aplicar Devolutiva | Fiscal | Justificar irregularidades encontradas em itens específicos. |
| **UC05** | Responder Pendência | RT | Visualizar itens não conformes e anexar provas da resolução. |
| **UC06** | Validar Evidência | Fiscal | Analisar se a prova enviada pelo RT é suficiente para sanar o item. |
| **UC07** | Acompanhar Timeline | Todos | Visualizar o histórico de mudanças e comentários em cada item. |
| **UC08** | Finalizar Inspeção | Fiscal | Encerrar o processo após todos os itens críticos serem resolvidos. |
---
## 🚀 Tecnologias
- **Backend:** Node.js, Fastify, Prisma, TypeScript, PostgreSQL.
- **Frontend:** React, Vite, TanStack Query, Zustand, TailwindCSS.
- **Comunicação:** REST API, Socket.io (Real-time).
---
## 🏗️ Arquitetura
O projeto utiliza uma separação clara entre camadas:
- **Controllers:** Porta de entrada das requisições HTTP.
- **Use Cases:** Implementação pura das regras de negócio.
- **Repositories:** Abstração da persistência de dados.

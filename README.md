# 🐾 AmorPet — Sistema de Agendamento e Gestão de Pets

O **AmorPet** é um sistema completo (Full Stack) desenvolvido para pet shops e clínicas veterinárias. O projeto permite que clientes criem suas contas, gerenciem o cadastro de seus pets e agendem consultas ou serviços (como banho, tosa e vacinas) escolhendo horários disponíveis, visualizando tudo em um painel interativo (Dashboard).

Este projeto foi construído seguindo boas práticas de arquitetura, segurança e organização de código, ideal para demonstrar habilidades de desenvolvimento backend e frontend.

---

## 🚀 Tecnologias Utilizadas

### Backend
* **Runtime:** Node.js (com suporte nativo a ES Modules)
* **Framework:** Express.js
* **Banco de Dados:** MySQL
* **ORM:** Sequelize
* **Segurança:** 
  * Criptografia de senhas com `bcrypt`
  * Autenticação via JSON Web Tokens (`JWT`)
  * Proteção contra ataques de força bruta com `express-rate-limit`
  * CORS habilitado para segurança do domínio

### Frontend
* **Biblioteca:** React.js (com React Router v6 para navegação)
* **Integração:** Axios (com interceptadores de requisição/resposta para renovação e envio de token JWT)
* **Animações:** Framer Motion (para transições suaves na interface)
* **Estilização:** CSS Vanilla estruturado

---



## 🔒 Boas Práticas e Segurança Implementadas
* **Proteção de Rotas:** O middleware de autenticação verifica o token JWT em todas as rotas privadas de clientes, pets e agendamentos.
* **Segurança de Login:** O endpoint de autenticação está protegido com limitação de requisições (`express-rate-limit`) para prevenir ataques de dicionário ou força bruta.
* **Token Expirável:** Os tokens JWT gerados expiram automaticamente em 1 hora, minimizando riscos de segurança.
* **Criptografia de Senha:** As senhas dos usuários nunca são salvas em texto puro no banco de dados; utiliza-se criptografia com salting (`bcrypt`).

Controle de Acesso e Segregação de Dados SQL
Este projeto implementa uma arquitetura de banco de dados relacional focada em Segurança de Dados e Privilégios de Usuário (RBAC). O objetivo principal é demonstrar como restringir o acesso a informações sensíveis (como CPFs e dados financeiros) utilizando uma camada de abstração com Views e Schemas.

🔹 Pilares Técnicos:
Abstração de Dados: Utilização de VIEW para filtrar colunas específicas de tabelas mestre, garantindo que o usuário final veja apenas o necessário para sua função.

Segregação por Schemas: Organização lógica das permissões dividida em três frentes: Acadêmico, Financeiro e Suporte.

Políticas de Role (RBAC): Implementação de papéis específicos (Roles) com senhas criptografadas e controle de privilégios via comandos GRANT e REVOKE.

Integridade Referencial: Estrutura robusta com chaves primárias (SERIAL PRIMARY KEY) e chaves estrangeiras (REFERENCES) para manter a consistência entre alunos, matrículas e pagamentos.

🔹 Fluxo de Operação:
Criação: Definição das tabelas de base e inserção de dados de teste.

Segurança: Bloqueio total de acesso ao público (REVOKE ALL) e liberação granular por departamento.

Validação: Scripts de teste que alternam entre usuários (SET ROLE) para validar se as restrições de segurança estão ativas.

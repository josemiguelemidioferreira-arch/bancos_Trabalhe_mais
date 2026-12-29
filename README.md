#  Trabalhe+ — Banco de Dados

##  Sobre o projeto

O **Trabalhe+** é um projeto de banco de dados desenvolvido para um marketplace de profissionais e serviços.

A proposta é conectar clientes a profissionais de diferentes áreas, permitindo o cadastro de usuários, profissões, serviços, solicitações, pagamentos e avaliações.

O banco de dados foi desenvolvido utilizando **MySQL**, com estrutura relacional e organização baseada nas três primeiras formas normais (1FN, 2FN e 3FN).

##  Objetivo

Desenvolver uma estrutura de banco de dados capaz de armazenar e organizar as principais informações de uma plataforma de contratação de serviços.

O sistema permite:

- Cadastrar clientes e profissionais.
- Registrar endereços dos usuários.
- Cadastrar diferentes profissões.
- Registrar profissionais e suas experiências.
- Cadastrar serviços e preços.
- Registrar solicitações de serviços.
- Controlar pagamentos.
- Armazenar avaliações dos profissionais.

##  Estrutura do banco de dados

O banco de dados `TrabalheMaisDB` possui 8 tabelas principais:

| Tabela | Função |
|---|---|
| Usuario | Cadastro de clientes e profissionais |
| Endereco | Armazenamento dos endereços |
| Profissao | Cadastro das categorias profissionais |
| Profissional | Informações específicas dos profissionais |
| Servico | Serviços oferecidos |
| Solicitacao | Solicitações realizadas pelos clientes |
| Pagamento | Controle dos pagamentos |
| Avaliacao | Avaliações dos serviços |

##  Relacionamentos

O banco utiliza chaves primárias (PRIMARY KEY) e chaves estrangeiras (FOREIGN KEY) para estabelecer os relacionamentos entre as tabelas.

Principais relacionamentos:

- Um usuário pode possuir vários endereços.
- Um usuário profissional possui um cadastro profissional.
- Uma profissão pode estar associada a diferentes profissionais.
- Um profissional pode oferecer vários serviços.
- Um cliente pode realizar várias solicitações.
- Uma solicitação pode possuir pagamentos.
- Uma solicitação pode receber uma avaliação.

##  Tecnologias utilizadas

- MySQL
- SQL
- Modelagem de banco de dados relacional
- Normalização de dados

##  Conceitos SQL aplicados

Durante o desenvolvimento foram utilizados os seguintes comandos e recursos:

**DDL (Data Definition Language)**
- CREATE DATABASE
- CREATE TABLE
- DROP DATABASE

**DML (Data Manipulation Language)**
- INSERT INTO

**DQL (Data Query Language)**
- SELECT
- INNER JOIN
- WHERE
- GROUP BY
- ORDER BY
- COUNT()
- SUM()
- AVG()
- ROUND()

Também foram utilizadas restrições como:
- PRIMARY KEY
- FOREIGN KEY
- NOT NULL
- UNIQUE
- DEFAULT
- CHECK
- AUTO_INCREMENT

## Consultas desenvolvidas

O projeto contém 6 consultas para extração de informações:

1. Listagem de profissionais e suas profissões.
2. Listagem dos serviços disponíveis.
3. Visualização das solicitações realizadas pelos clientes.
4. Total de serviços concluídos e faturamento bruto por profissional.
5. Média das avaliações dos profissionais.
6. Listagem dos pagamentos aprovados.

##  Como executar o projeto

1. Instale o MySQL Server.
2. Abra o MySQL Workbench ou outro ambiente compatível.
3. Abra o arquivo SQL do projeto.
4. Execute o script completo.
5. O banco `TrabalheMaisDB` será criado e preenchido com dados de exemplo.
6. Execute as consultas para visualizar os resultados.

**Atenção:** o script utiliza `DROP DATABASE IF EXISTS`, portanto, se já existir um banco com esse nome, ele será apagado e recriado.

##  Autor

José Miguel Emídio Ferreira

Projeto desenvolvido como atividade prática de banco de dados, com foco em modelagem relacional, normalização e utilização da linguagem SQL.

---

⭐ Projeto acadêmico — Trabalhe+.

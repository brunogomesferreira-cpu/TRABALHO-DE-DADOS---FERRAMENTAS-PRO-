1. Descrição da empresa

A Ferramentas Pro é uma loja de ferramentas de médio porte que comercializa ferramentas manuais, elétricas, equipamentos de jardinagem e materiais de construção.

Atende pessoas físicas, como clientes de bairro e pessoas que realizam pequenos reparos, e empresas, como construtoras, marceneiros e prestadores de serviços.

A empresa possui aproximadamente 10 funcionários, entre vendedores, caixas, estoquistas e gerente, além de trabalhar com diversos fornecedores.

2. Problema a ser resolvido

Atualmente, os controles da empresa são realizados por meio de cadernos e planilhas separadas, ocasionando problemas como:

Vendas sem registro confiável: dificuldade para identificar quem realizou a venda, para quem e quais produtos foram vendidos.

Estoque desatualizado: falta de controle sobre produtos disponíveis e quantidades mínimas.

Clientes sem cadastro: ausência de histórico de compras e informações de contato.

Compras de reposição sem critério: dificuldade para identificar quais fornecedores entregam determinados produtos.

O objetivo do sistema é centralizar as informações de vendas, estoque, clientes e fornecedores, permitindo consultar históricos, controlar reposições e calcular valores automaticamente.

## 2. Modelagem Conceitual

O modelo conceitual apresenta as entidades, atributos,
relacionamentos e cardinalidades do sistema Ferramentas Pro.

## 2. Modelagem Conceitual

O modelo conceitual apresenta as entidades, atributos e relacionamentos do sistema Ferramentas Pro.

![MER](01-DIAGRAMAS/MER.png)

3. Entidades e atributos

O banco de dados é composto pelas seguintes entidades:

Entidade

Principais atributos

CLIENTE

id_cliente (PK), nome, cpf_cnpj, endereço, telefone, email, data_nascimento, idade, data_cadastro

FUNCIONARIO

id_funcionario (PK), nome, cpf, cargo, salario, data_admissao, tempo_de_empresa

USUARIO_SISTEMA

id_usuario (PK), login, senha_hash, nivel_acesso, id_funcionario (FK, único)

CATEGORIA

id_categoria (PK), nome, descricao

PRODUTO

id_produto (PK), nome, descricao, marca, preco_custo, preco_venda, margem_lucro, id_categoria (FK)

ESTOQUE

id_estoque (PK), quantidade_atual, quantidade_minima, localizacao_prateleira, data_ultima_atualizacao, id_produto (FK, único)

FORNECEDOR

id_fornecedor (PK), razao_social, cnpj, telefone, email, cidade

VENDA

id_venda (PK), data_venda, forma_pagamento, status, valor_total, id_cliente (FK), id_funcionario (FK)

Entidades associativas

As entidades associativas são utilizadas para resolver relacionamentos muitos para muitos (N:N).

Entidade

Atributos

ITEM_VENDA

id_venda (PK, FK), id_produto (PK, FK), quantidade, preco_unitario, subtotal

FORNECIMENTO

id_fornecedor (PK, FK), id_produto (PK, FK), preco_compra, prazo_entrega_dias

Atributos derivados

Alguns atributos são calculados automaticamente a partir de outras informações:

Idade: ano atual menos ano de nascimento.

Tempo de empresa: diferença entre a data atual e a data de admissão.

Margem de lucro: (preço de venda − preço de custo) / preço de custo × 100.

Subtotal: quantidade × preço unitário.

Valor total: soma dos subtotais dos itens de uma venda.
## 3. Modelagem Lógica

O modelo lógico apresenta a estrutura das tabelas,
chaves primárias, chaves estrangeiras e relacionamentos
do banco de dados.

## 3. Modelagem Lógica

O modelo lógico apresenta as tabelas, chaves primárias e chaves estrangeiras do banco de dados.

![DER](01-DIAGRAMAS/DER.png)


4. Relacionamentos e cardinalidades

Relacionamento

Entidades

Cardinalidade

Efetua

CLIENTE → VENDA

1:N

Realiza

FUNCIONARIO → VENDA

1:N

Classifica

CATEGORIA → PRODUTO

1:N

Possui

PRODUTO ↔ ESTOQUE

1:1

Acessa

FUNCIONARIO ↔ USUARIO_SISTEMA

1:1

Contém

VENDA ↔ PRODUTO (via ITEM_VENDA)

N:N

Fornece

FORNECEDOR ↔ PRODUTO (via FORNECIMENTO)

N:N

## 4. Modelagem Física

A implementação física do banco de dados Ferramentas Pro foi realizada no Supabase, utilizando PostgreSQL.

### Estrutura do banco de dados

![Estrutura](./03-PRINTS-SUPABASE/Captura%20de%20tela%202026-11-21%20165905.png)

### Prints da implementação

![Print 4](./03-PRINTS-SUPABASE/PRINT%204.png)

![Print 5](./03-PRINTS-SUPABASE/PRINT%205%20.png)

![Print 6](./03-PRINTS-SUPABASE/PRINT%206.png)

![Print 7](./03-PRINTS-SUPABASE/PRINT%207.png)

![Print 8](./03-PRINTS-SUPABASE/PRINT%208.png)

![Print 9](./03-PRINTS-SUPABASE/PRINT%209.png)

![Print 10](./03-PRINTS-SUPABASE/PRINT%2010.png)

![Print 11](./03-PRINTS-SUPABASE/PRINT%2011.png)

![Print 12](./03-PRINTS-SUPABASE/PRINT%2012.png)

![Print 13](./03-PRINTS-SUPABASE/PRINT%2013.png)

---





5. Estrutura do repositório

O projeto está organizado nas seguintes pastas:

FERRAMENTAS-PRO/
│
├── 01-DIAGRAMAS/
│   └── Diagramas MER e DER
│
├── 03-PRINTS-SUPABASE/
│   └── Imagens da implementação
│
├── 04-OPERACOES-CRUD/
│   └── Prints das operações CRUD
│
├── 05-RELATORIOS/
│   └── Prints dos relatórios
│
└── README.md

## 5. Dados

O banco de dados Ferramentas Pro foi populado com registros para simular o funcionamento de uma loja de ferramentas e permitir a realização de consultas, operações CRUD e relatórios.

### Clientes

![Clientes](./06-DADOS-CADASTRADOS/CLIENTE.png)

### Telefones dos clientes

![Telefones](./06-DADOS-CADASTRADOS/CLIENTE_TELEFONE.png)

### Estoque

![Estoque](./06-DADOS-CADASTRADOS/ESTOQUE.png)

### Funcionários

![Funcionarios](./06-DADOS-CADASTRADOS/FUNCIONARIO.png)

### Itens de venda

![Itens de venda](./06-DADOS-CADASTRADOS/ITEM_VENDA.png)

### Produtos

![Produtos](./06-DADOS-CADASTRADOS/PRODUTO.png)

### Vendas

![Vendas](./06-DADOS-CADASTRADOS/VENDA.png)

---


6. Tecnologias e ferramentas

Supabase: implementação e gerenciamento do banco de dados.

PostgreSQL: sistema de gerenciamento de banco de dados.

GitHub: armazenamento e documentação do projeto.
## 6. CRUD

### INSERT — Inserção de dados

![INSERT](04-OPERACOES-CRUD/INSERT.png)

### SELECT — Consulta de dados

![SELECT](04-OPERACOES-CRUD/SELECT.png)

### UPDATE — Atualização de dados

![UPDATE](04-OPERACOES-CRUD/UPDATE.png)

### DELETE — Exclusão de dados

![DELETE](04-OPERACOES-CRUD/DELETE.png)
7. Objetivo final

Desenvolver um banco de dados organizado e funcional para a loja Ferramentas Pro, permitindo melhorar o controle de clientes, funcionários, produtos, fornecedores, estoque e vendas.

O projeto demonstra a aplicação prática dos conceitos de modelagem de dados, relacionamentos, integridade referencial e operações em banco de dados.

Projeto acadêmico — Ferramentas Pro

## 7. Relatórios

Os relatórios foram desenvolvidos utilizando consultas SQL no Supabase, com o objetivo de analisar os dados armazenados no banco de dados Ferramentas Pro e auxiliar na gestão da empresa.

### Relatório 1

![Relatório 1](./05-RELATORIOS/RELATORIO%201.png)

### Relatório 2

![Relatório 2](./05-RELATORIOS/RELATORIO%202.png)

### Relatório 3

![Relatório 3](./05-RELATORIOS/RELATORIO%203%20.png)

### Relatório 4

![Relatório 4](./05-RELATORIOS/RELATORIO%204.png)

### Relatório 5

![Relatório 5](./05-RELATORIOS/RELATORIO%205%20.png)

### Relatório 6

![Relatório 6](./05-RELATORIOS/RELATORIO%206.png)

### Relatório 7

![Relatório 7](./05-RELATORIOS/RELATORIO%207.png)

### Relatório 8

![Relatório 8](./05-RELATORIOS/RELATORIO%208.png)

### Relatório 9

![Relatório 9](./05-RELATORIOS/RELATORIO%209%20.png)

### Relatório 10

![Relatório 10](./05-RELATORIOS/RELATORIO%2010.png)

---

Desenvolvimento de Banco de Dados.




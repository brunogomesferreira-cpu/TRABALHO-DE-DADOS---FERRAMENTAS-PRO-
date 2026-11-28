# TRABALHO-DE-DADOS--FERRAMENTAS-PRO-
TRABALHO DE DADOS - FERRAMENTAS PRO 
Projeto de Banco de Dados: Loja de Ferramentas “  FERRAMENTAS PRO  ”
1. Descrição da empresa

A Ferramenta PRO é uma loja de ferramentas de médio porte que vende ferramentas manuais, elétricas, de jardinagem e materiais de construção. Atende pessoas físicas (clientes de bairro, pequenos reparos) e empresas (construtoras, marceneiros, prestadores de serviço). Tem cerca de 10 funcionários entre vendedores, caixas, estoquistas e gerente, e trabalha com vários fornecedores.

2. Problema a ser resolvido

Hoje os controles são feitos em cadernos e planilhas soltas, o que causa:

Vendas sem registro confiável: não se sabe quem vendeu, para quem e o que foi vendido.
Estoque desatualizado: produtos vendidos sem estar disponíveis, ou parados sem controle de quantidade mínima.
Clientes sem cadastro: não há histórico de compras nem contato para promoções.
Compras de reposição sem critério: não se sabe qual fornecedor entrega qual produto.

O sistema vai centralizar vendas, estoque e clientes, permitindo consultar o histórico, controlar a reposição e calcular totais automaticamente.

3. Entidades e atributos



Entidade	Atributos
CLIENTE	id_cliente (PK), nome (C: primeiro_nome, sobrenome), cpf_cnpj, endereço (C: rua, numero, bairro, cidade, uf, cep), telefone (M), email, data_nascimento, idade , data_cadastro
FUNCIONARIO	id_funcionario (PK), nome, cpf, cargo, salario, data_admissao, tempo_de_empresa 
USUARIO_SISTEMA	id_usuario (PK), login, senha_hash, nivel_acesso, id_funcionario (FK, único)
CATEGORIA	id_categoria (PK), nome, descricao
PRODUTO	id_produto (PK), nome, descricao, marca, preco_custo, preco_venda, margem_lucro , id_categoria (FK)
ESTOQUE	id_estoque (PK), quantidade_atual, quantidade_minima, localizacao_prateleira, data_ultima_atualizacao, id_produto (FK, único)
FORNECEDOR	id_fornecedor (PK), razao_social, cnpj, telefone (M), email, cidade
VENDA	id_venda (PK), data_venda, forma_pagamento, status, valor_total , id_cliente (FK), id_funcionario (FK)

Entidades associativas (resolvem os N:N):

Entidade	Atributos
ITEM_VENDA	id_venda (PK, FK), id_produto (PK, FK), quantidade, preco_unitario, subtotal 
FORNECIMENTO	id_fornecedor (PK, FK), id_produto (PK, FK), preco_compra, prazo_entrega_dias
Atributos derivados e como são calculados
idade = ano atual − ano de data_nascimento
tempo_de_empresa = hoje − data_admissao
margem_lucro = (preco_venda − preco_custo) / preco_custo × 100
subtotal = quantidade × preco_unitario
valor_total = soma dos subtotais dos itens da venda



4. Relacionamentos
Relacionamento	Entidades	Cardinalidade	Tipo
efetua	CLIENTE → VENDA	Um cliente efetua muitas vendas; cada venda é de um cliente	1:N
realiza	FUNCIONARIO → VENDA	Um funcionário realiza muitas vendas	1:N
classifica	CATEGORIA → PRODUTO	Uma categoria tem muitos produtos	1:N
possui	PRODUTO ↔️ ESTOQUE	Cada produto tem um registro de estoque e vice-versa	1:1
acessa	FUNCIONARIO ↔️ USUARIO_SISTEMA	Cada funcionário tem no máximo um usuário de sistema	1:1
contém	VENDA ↔️ PRODUTO (via ITEM_VENDA)	Uma venda tem vários produtos; um produto está em várias vendas	N:N
fornece	FORNECEDOR ↔️ PRODUTO (via FORNECIMENTO)	Um fornecedor fornece vários produtos; um produto pode ter vários fornecedores	N:N





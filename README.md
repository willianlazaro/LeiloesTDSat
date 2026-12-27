# LeiloesTDSat

## Sobre o projeto

O LeiloesTDSat é um sistema desktop para uma casa de leilões. Ele serve para cadastrar os produtos que vão a leilão e consultar os itens cadastrados, com o nome, o valor e o status de cada um ("A Venda" ou "Vendido").

## Funcionalidades

- Cadastro de produtos no banco de dados, com mensagem de sucesso ou erro
- Listagem de todos os produtos cadastrados
- Venda de um produto pelo ID, que muda o status para "Vendido"
- Tela de vendas, com apenas os produtos vendidos

## Tecnologias utilizadas

- Java 18 (interface gráfica em Swing)
- MySQL (banco de dados `uc11`)
- JDBC (MySQL Connector/J)
- Apache NetBeans
- Git e GitHub

## Como preparar o ambiente

1. Execute o arquivo `banco/uc11.sql` no MySQL. Ele cria o banco `uc11`, a tabela `produtos` e o usuário da aplicação.
2. Abra a pasta do projeto no Apache NetBeans.
3. Execute o projeto. A tela de cadastro abre primeiro.

## Autor

Willian Lázaro

Projeto da UC11 do curso Técnico em Desenvolvimento de Sistemas (Senac EAD).

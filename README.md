# Modelagem de Banco de Dados - E-commerce

Este repositório contém a modelagem lógica e o script de criação do banco de dados para um sistema de e-commerce.

## 📌 Funcionalidades Modeladas
- Cadastro unificado de Clientes (Pessoa Física com CPF ou Pessoa Jurídica com CNPJ).
- Controle de Pedidos e Entregas vinculadas (relação 1:1 opcional).
- Fluxo de Pagamentos múltiplos por pedido (suporta até 2 cartões, PIX ou Boleto).
- Controle de Estoque de Produtos por Vendedor.

## 🗺️ Diagrama EER
![Diagrama do Banco de Dados](diagrama_Ecommerce.png)

## 🚀 Como Executar
O script para criação de todas as tabelas está disponível no arquivo script_banco.sql.

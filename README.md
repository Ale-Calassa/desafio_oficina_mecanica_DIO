# 🔧 Sistema de Gerenciamento de Ordens de Serviço para Oficina Mecânica
Este projeto tem como objetivo desenvolver um sistema completo de controle e gerenciamento de ordens de serviço em uma oficina mecânica, utilizando modelagem de dados com MySQL Workbench.

## 📋 Descrição do Sistema
Clientes levam seus veículos à oficina para consertos ou revisões periódicas. Cada veículo é atribuído a uma equipe de mecânicos, responsável por:

- Diagnosticar os serviços necessários

- Preencher a Ordem de Serviço (OS) com data prevista de entrega

- Calcular o valor total da OS com base:

  - Na tabela de referência de mão de obra

  - Nos valores das peças utilizadas

- Solicitar a autorização do cliente

- Executar os serviços conforme aprovado

## 🧑‍🔧 Estrutura de Dados
O sistema contempla os seguintes elementos:

- Mecânicos: código, nome, endereço e especialidade

- Ordem de Serviço (OS):

  - Número da OS

  - Data de emissão

  - Valor total

  - Status (pendente, em execução, concluída, etc.)

  - Data prevista para conclusão

## 🛠️ Tecnologias Utilizadas
- MySQL Workbench (modelagem e diagrama ER)
- GitHub (versionamento e documentação)

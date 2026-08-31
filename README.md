# Boxio

> Sistema desktop de gestão e controle de estoque com foco em confiabilidade do saldo, rastreabilidade de movimentações e prevenção de falta inesperada de materiais.

![Python](https://img.shields.io/badge/Python-3.13+-blue)
![PySide6](https://img.shields.io/badge/UI-PySide6-green)
![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL%20%7C%20Neon-blue)
![SQLAlchemy](https://img.shields.io/badge/ORM-SQLAlchemy-red)
![Cloudflare](https://img.shields.io/badge/Cloud-Cloudflare-orange)
![Windows](https://img.shields.io/badge/Platform-Windows-lightgrey)

## Sobre o projeto

O **Boxio** é um projeto autoral de software desktop desenvolvido para tornar o controle de estoque mais confiável e próximo da realidade operacional.

A proposta surgiu de um problema recorrente em operações que dependem de materiais físicos: divergências entre o saldo registrado e a disponibilidade real podem ser percebidas somente quando um item já está em falta ou abaixo do necessário.

O sistema centraliza cadastros, entradas, saídas, lotes, validade, compras, histórico e indicadores, buscando aumentar a rastreabilidade das operações e reduzir surpresas durante o uso diário do estoque.

> Este repositório apresenta tecnicamente o projeto. O código-fonte completo é mantido em repositório privado por se tratar de um software autoral com utilização comercial.

---

## Problema

Controles de estoque baseados em registros descentralizados, planilhas ou processos manuais podem gerar:

- divergências entre saldo registrado e saldo disponível;
- baixa inesperada de materiais;
- dificuldade de rastrear entradas e saídas;
- pouca visibilidade sobre lotes e validade;
- retrabalho durante conferências;
- dificuldade para operar o mesmo sistema em múltiplos computadores;
- risco de mistura de dados quando o software atende organizações diferentes.

O Boxio foi estruturado para atacar esses pontos com controle transacional, rastreabilidade e isolamento de dados.

---

## Principais funcionalidades

### Estoque e materiais

- Cadastro e manutenção de produtos e materiais.
- Controle de quantidade, unidade, categoria, fornecedor e validade.
- Regras específicas para unidades inteiras e fracionáveis.
- Alertas e acompanhamento de disponibilidade.

### Movimentações

- Entradas, saídas e ajustes.
- Histórico de movimentações.
- Rastreabilidade por lote.
- Movimentações multilote dentro de uma mesma operação.
- Revisão consolidada antes da confirmação.
- Validação de disponibilidade antes da baixa.

### Lotes e validade

- Controle de lotes.
- Quantidade disponível por lote.
- Datas de validade.
- Seleção do lote durante a movimentação.
- Ordenação cronológica correta de datas e horários.

### Compras

- Solicitações de compra.
- Acompanhamento de pendências.
- Recebimento e finalização.
- Histórico de compras e atividades recentes.

### Clientes e informações consolidadas

- Cadastro e pesquisa de clientes.
- Busca insensível a acentos.
- Painel de análise de cliente.
- Histórico e indicadores consolidados.

### Produtividade

- Filtros avançados.
- Exportação de dados para Excel.
- Tabelas com ordenação tipada.
- Interface responsiva e padronizada.
- Cache local.

### Multiempresa e segurança

- Bancos PostgreSQL/Neon separados por organização.
- Identificação e validação de tenant.
- Credenciais independentes por empresa.
- Uso de role PostgreSQL com privilégios limitados.
- Licenciamento por computador.
- Prevenção de consumo duplicado de licenças pelo mesmo dispositivo.

---

## Destaque técnico: movimentação multilote

Um mesmo produto pode ter sua saída distribuída entre lotes diferentes dentro de uma única operação.

Exemplo:

```text
Produto: Item A

Lote 1 → Saída → 2 unidades
Lote 2 → Saída → 3 unidades

Total → 5 unidades

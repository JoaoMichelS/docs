---
title: "Cotação por Carregamento"
description: "Como consultar os pedidos por número de carregamento"
icon: "boxes-stacked"
---

# Cotação por Carregamento

Esta tela é uma **lista de consulta**: mostra os pedidos e o carregamento de cada um. Não é possível cotar nem agrupar por ela.

Para acessar, navegue até **100 - Gestão de Fretes > Gestão de Cotação > Cotação por Carregamento > 104 - Cot. Carregamento** e use os filtros de **filial** e **número de carregamento**.

| Para | Use |
|------|-----|
| Cotar ou agrupar pedidos de um carregamento | **101 - Inserir Cotação** |
| Aplicar a cotação padrão a um carregamento | **109 - Inserir Coleta**, com a opção de usar cotação padrão |
| Aprovar | [105 - Aprovar Cotação](/gestao-frete/aprovacao-cotacao) |

## Tabela de Pedidos

A tabela exibe os pedidos disponíveis com as seguintes colunas:

| Coluna | Descrição |
|--------|-----------|
| **Data** | Data do pedido |
| **Tipo** | Tipo do pedido |
| **N. Pedido** | Número do pedido |
| **Filial** | Filial de origem |
| **Agrupamento** | Grupo de carregamento (se já agrupado) |
| **Valor** | Valor total do pedido |
| **Cod. Cliente** | Código do cliente |
| **Cliente** | Nome do cliente |
| **Documento** | CNPJ/CPF do cliente |
| **Peso (Kg)** | Peso total |
| **N. Carregamento** | Número do carregamento |
| **Data Entrega** | Data prevista de entrega |
| **Tipo Frete Redespacho** | CIF ou FOB (redespacho) |
| **Tipo Frete Padrão** | CIF, FOB, Gratuito, Próprio CIF, Próprio FOB, Terceiro |
| **Praça** | Praça de destino |
| **Município** | Município de destino |
| **Estado** | Estado de destino |

## Filtros Disponíveis

| Filtro | Descrição |
|--------|-----------|
| **Filial** | Filtrar por filial de origem |
| **N. Carregamento** | Filtrar por número de carregamento |
| **Data (de/até)** | Período dos pedidos |
| **Cliente** | Nome do cliente |
| **Estado** | Estado de destino |

## Cotações Agrupadas

Quando pedidos são agrupados na 101, o sistema registra o vínculo na tabela de carregamentos agrupados. Na tela de aprovação, o gestor visualiza o grupo completo e pode aprovar todos os pedidos do carregamento de uma vez.

<Note>
  O agrupamento por carregamento é especialmente útil para otimizar custos de frete, pois permite negociar um valor único para múltiplas entregas na mesma rota.
</Note>

## Interação com Redespacho e Aprovações

- O caminho oficial de **aplicação** da cotação padrão é a criação de coleta (rotina 109). No agrupamento por carregamento da 101, um pedido que já tenha **perna de redespacho aplicada** bloqueia o (re)agrupamento até a coleta padrão ser cancelada.
- A aprovação de cotação de carregamento **nunca sobrescreve** uma aprovação individual do gestor (slots 1..8) — o sistema bloqueia com a lista dos pedidos.
- Pedido de redespacho que recebeu a perna 2 **não aparece** na listagem de aprovados 'C' desta tela — a perna é visível na 105 (selo/bloco) e na conferência 108 (coluna Vlr Redespacho).

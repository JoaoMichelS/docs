---
title: "Visão Geral - Cotações"
description: "Tipos de cotação disponíveis e quando usar cada um"
icon: "file-invoice-dollar"
---

# Visão Geral — Cotações

O Alpex Digital Hub oferece diferentes tipos de cotação para atender cenários distintos no processo logístico. Entender quando usar cada tipo é fundamental para otimizar o fluxo de trabalho.

## Tipos de Cotação

| Tipo | Código | Descrição | Melhor para |
|------|--------|-----------|-------------|
| **Inserir Cotação** | 101 | Cotação direta vinculada a pedidos do ERP, um a um ou agrupados | Pedidos já existentes no sistema |
| **Cotação Avulsa** | 102 | Cotação individual por cliente, não vinculada a pedido ERP | Fretes avulsos ou extraordinários |
| **Cotação Padrão** | 103 | Tabela fixa de valores por tipo de veículo | Rotas e veículos com preço tabelado |
| **Cotação por Carregamento** | 104 | Lista dos pedidos por carregamento, só para consulta | Conferir os pedidos de um carregamento |
| **Pré-Cotação** | 106 | Preparação de dados para cotação futura | Envio prévio para transportadoras |

## Fluxograma de Decisão

```mermaid
flowchart TD
    START["Preciso cotar um frete"] --> Q1{"O pedido já existe\nno ERP?"}

    Q1 -->|"Sim"| Q2{"Preciso agrupar vários\npedidos no mesmo veículo?"}
    Q1 -->|"Não"| AVULSA["Cotação Avulsa\n(102)"]

    Q2 -->|"Sim"| CARREGAMENTO["Inserir Cotação (101)\nagrupando os pedidos"]
    Q2 -->|"Não"| Q3{"Existe tabela de preço\nfixo para essa rota?"}

    Q3 -->|"Sim"| PADRAO["Cotação Padrão\n(103)"]
    Q3 -->|"Não"| Q4{"Preciso enviar dados\npara transportadoras\nantes de cotar?"}

    Q4 -->|"Sim"| PRECOT["Pré-Cotação (106)\n→ depois Inserir Cotação"]
    Q4 -->|"Não"| INSERIR["Inserir Cotação\n(101)"]

    style AVULSA fill:#E3F2FD,stroke:#1976D2
    style CARREGAMENTO fill:#E3F2FD,stroke:#1976D2
    style PADRAO fill:#E3F2FD,stroke:#1976D2
    style PRECOT fill:#E3F2FD,stroke:#1976D2
    style INSERIR fill:#E3F2FD,stroke:#1976D2
```

## Funcionalidades Comuns a Todas as Cotações

- **Filtros avançados** — cada tela possui filtros específicos para localizar cotações
- **Personalização de colunas** — reordenar e ocultar colunas conforme sua preferência
- **Exportação para Excel** — exportar dados filtrados para planilha
- **Ordenação** — clicar no cabeçalho da coluna para ordenar crescente/decrescente
- **Paginação** — navegação por páginas para grandes volumes de dados

## Fluxo Após a Cotação

Após criar uma cotação (em qualquer modalidade), o próximo passo é a **aprovação pelo gestor** na tela de [Aprovar Cotação](/gestao-frete/aprovacao-cotacao).

<Note>
  Cada tipo de cotação gera registros que aparecem automaticamente na tela de aprovação. O gestor não precisa saber em qual tela a cotação foi criada — todas convergem para o mesmo fluxo de aprovação.
</Note>

## Pedidos com Redespacho (duas pernas de frete)

Um pedido passa a ter **duas precificações** quando já tem cotação **registrada ou aprovada** na 101/105 e recebe uma coleta com **cotação padrão** — a decisão é 100% pelo estado do pedido (o campo `FRETEREDESPACHO` do ERP é apenas informativo):

1. **Perna principal** — cotação normal (101), aprovada pelo gestor na tela 105;
2. **Perna de redespacho** — cotação padrão (103), aplicada automaticamente na criação da coleta, gravada em campos próprios (`VALORCOTREDESP*`) sem tocar a aprovação da perna principal.

As duas pernas coexistem em qualquer ordem e são **somadas** no Valor Aprovado da conferência de CTE (108). O cancelamento da coleta remove apenas a perna de redespacho. Detalhes em [Cotação Padrão](/gestao-frete/cotacao/cotacao-padrao) e [Criar Coleta](/gestao-frete/coleta/criar-coleta).

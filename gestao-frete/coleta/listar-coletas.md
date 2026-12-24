---
title: "Listar e Gerenciar Coletas"
description: "Como visualizar, editar e gerenciar coletas de frete"
icon: "list-check"
---

# Listar e Gerenciar Coletas

A tela de lista de coletas permite visualizar, editar e gerenciar todas as coletas registradas no sistema.

## Acessar a Lista

No menu lateral, navegue até **100 - Gestão de Fretes > Coletas > 109 - Inserir Coleta**. A mesma tela cria e lista as coletas.

<Note>
  A antiga **111 - Lista de Coletas** saiu do sistema, e o endereço dela leva para esta tela. Se aparecer uma página pedindo acesso, solicite a rotina **109**.
</Note>

## Tabela de Coletas

A tabela exibe todas as coletas com informações resumidas:

| Coluna | Descrição |
|--------|-----------|
| **Status** | Situação da coleta (Pendente, Confirmada, Em trânsito, Concluída, Cancelada ou Recusada) |
| **Transportadora** | Nome da transportadora |
| **N. Carregamento** | Número do carregamento |
| **Data de Chegada** | Data prevista de chegada |
| **Motorista** | Nome do motorista |
| **Veículo** | Tipo e placa do veículo |
| **Ações** | Botões de editar, visualizar PDF e histórico |

## Filtros Disponíveis

| Filtro | Descrição |
|--------|-----------|
| **Status** | Filtrar por status |
| **Transportadora** | Filtrar por transportadora |
| **N. Carregamento** | Filtrar por número de carregamento |
| **Gerada e Chegada (de/até)** | Filtrar pela data em que a coleta foi gerada ou pela data de chegada |

## Editar uma Coleta

<Steps>
  <Step title="Localizar a coleta">
    Use os filtros para encontrar a coleta desejada.
  </Step>
  <Step title="Clicar em Editar">
    Clique no botão **Editar** (ícone de lápis) na coluna de ações.
  </Step>
  <Step title="Informar justificativa">
    Ao editar uma coleta, é **obrigatório** informar uma justificativa para a alteração.
  </Step>
  <Step title="Alterar os campos">
    Modifique os campos necessários (motorista, veículo, data, etc.).
  </Step>
  <Step title="Salvar">
    Clique em **Salvar** para confirmar as alterações.
  </Step>
</Steps>

<Warning>
  Toda edição de coleta exige uma **justificativa obrigatória**. Essa informação é registrada no histórico de alterações para fins de auditoria.
</Warning>

## Cancelamento, Recusa e Frete dos Pedidos

Ao cancelar ou recusar uma coleta com cotação padrão, o sistema retira dos pedidos **somente o frete que essa coleta gravou**:

- a cotação aprovada pelo gestor na tela 105 nunca é apagada;
- o frete fica no pedido quando outra coleta ativa também o atende ou quando alguém mudou o valor depois;
- os pedidos em que o frete foi mantido aparecem no aviso e no histórico da coleta.

A mesma regra vale ao trocar ou tirar a **distribuidora** de uma coleta. Se nenhum pedido pode receber a distribuidora escolhida, nada é gravado e a tela diz o motivo.

<Warning>
  Coleta **recusada** não pode ser reaberta. Para atender os mesmos pedidos, crie outra coleta.
</Warning>

## Histórico de Alterações

Cada coleta mantém um registro completo de todas as alterações realizadas, incluindo:

- **Data e hora** da alteração
- **Usuário** que realizou a alteração
- **Campo alterado** — qual campo foi modificado
- **Valor anterior** — o que estava antes
- **Valor novo** — o que foi alterado
- **Justificativa** — motivo da alteração

Para visualizar o histórico, clique no botão **Histórico** na coluna de ações.

## Exportar para Excel

Clique em **Exportar** para baixar uma planilha com as coletas dos filtros aplicados. As notas de saída aparecem com a filial, no formato `filial/nota`.

<Note>
  Cada planilha vai até **5.000 coletas**. Acima disso, o sistema avisa: filtre por data, status ou transportadora e exporte de novo.
</Note>

## Download do PDF

Para baixar o PDF de uma coleta específica, clique no botão **PDF** na coluna de ações. O documento contém todos os dados da coleta, incluindo o QR Code de acesso.

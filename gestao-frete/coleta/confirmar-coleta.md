---
title: "Confirmar Coleta"
description: "Como confirmar o recebimento de uma coleta de frete"
icon: "circle-check"
---

# Confirmar Coleta

A confirmação de coleta é feita na portaria: registra que o veículo da transportadora chegou e foi conferido. Essa etapa muda o status da coleta de **Pendente** para **Confirmada**.

## Confirmar a Chegada

<Steps>
  <Step title="Acessar a tela">
    No menu lateral, navegue até **100 - Gestão de Fretes > Coletas > 110 - Confirmar Coleta**.
  </Step>
  <Step title="Localizar a coleta">
    Digite a chave de acesso ou use **Ler QR Code**, e clique em **Localizar coleta**.
  </Step>
  <Step title="Conferir os itens">
    No **Checklist de conformidade**, toque em cada item conferido. O botão de confirmar só é liberado com todos marcados.
  </Step>
  <Step title="Confirmar ou recusar">
    Clique em **Confirmar coleta** para liberar o veículo. Se algo não confere, clique em **Recusar coleta**: o histórico guarda o item que faltou e o aviso segue por e-mail.
  </Step>
</Steps>

Quando a chave não é aceita, a tela diz o motivo: chave não encontrada, chave vencida ou coleta já confirmada, concluída, cancelada ou recusada.

<Note>
  A chave vence quando a coleta fica pendente mais de **2 dias** depois da data de chegada. Chave vencida não confirma: peça uma chave nova.
</Note>

## Registrar a Saída

A lista **Coletas em andamento** mostra os veículos confirmados que ainda não saíram, mesmo quando o carregamento já foi fechado. Clique em **Registrar saída** quando o veículo sair. A saída pode ser registrada a qualquer momento.

## Status da Coleta

```mermaid
flowchart LR
    A["PENDENTE"] -->|"Confirmar"| B["CONFIRMADA"]
    B -->|"Registrar saída"| C["CONCLUÍDA"]
    A -->|"Recusar"| D["RECUSADA"]

    style A fill:#FFF3E0,stroke:#F57C00
    style B fill:#E8F5E9,stroke:#388E3C
    style C fill:#E8F5E9,stroke:#388E3C
    style D fill:#FFEBEE,stroke:#D32F2F
```

| Status | Descrição |
|--------|-----------|
| **PENDENTE** | Coleta agendada, aguardando a chegada do veículo |
| **CONFIRMADA** | Veículo conferido e liberado para carregar |
| **CONCLUÍDA** | Veículo já saiu |
| **RECUSADA** | Veículo não atendeu a algum item da conferência |

## Registro no Histórico

O sistema registra data, hora, usuário e mudança de status em cada confirmação, recusa e saída.

<Warning>
  Coleta **recusada** não pode ser reaberta. Para atender os mesmos pedidos, crie outra coleta.
</Warning>

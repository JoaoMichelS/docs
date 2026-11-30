---
title: "Criar Coleta"
description: "Como criar uma coleta de frete no Alpex Digital Hub"
icon: "box"
---

# Criar Coleta

A coleta é o agendamento da retirada de mercadorias pela transportadora. Após a aprovação da cotação, o operador cria a coleta informando os detalhes do veículo, motorista e horário.

## Preencher Formulário de Coleta

<Steps>
  <Step title="Acessar a tela">
    No menu lateral, navegue até **100 - Gestão de Fretes > Coletas > 109 - Inserir Coleta**.
  </Step>
  <Step title="Informar dados de agendamento">
    Preencha os campos de agendamento:
    - **Data de chegada** — data prevista de chegada do veículo
    - **Transportadora** — selecione a transportadora aprovada
    - **Número de carregamento** — informe o número do carregamento
  </Step>
  <Step title="Informar dados do motorista">
    Preencha os dados do motorista:
    - **Nome do motorista** — nome completo
    - **CPF** — documento do motorista
    - **CNH** — número da carteira de habilitação
    - **Telefone** — contato do motorista
  </Step>
  <Step title="Informar ajudante (opcional)">
    Se houver ajudante, preencha:
    - **Nome do ajudante**
    - **CPF do ajudante**
  </Step>
  <Step title="Informar dados do veículo">
    Preencha os dados do veículo:
    - **Tipo de veículo** — selecione o tipo
    - **Placa** — placa do veículo
    - **Refrigerado** — marque se o veículo é refrigerado
  </Step>
  <Step title="Adicionar observações">
    No campo **Observações**, inclua qualquer informação adicional relevante para a coleta.
  </Step>
  <Step title="Salvar a coleta">
    Clique em **Salvar** para registrar a coleta.
  </Step>
</Steps>

## O que Acontece Após Salvar

Ao salvar a coleta, o sistema executa automaticamente:

1. **Geração de chave de acesso** — uma chave única é criada para identificar a coleta
2. **Geração de QR Code** — um QR Code é gerado para facilitar a validação na portaria
3. **Envio de email** — um email automático é enviado para a transportadora com todos os detalhes da coleta
4. **Geração de PDF** — um PDF da coleta é gerado e pode ser baixado a qualquer momento

## Cotação Padrão e Redespacho

Quando a coleta usa **cotação padrão**, o sistema classifica cada pedido dos carregamentos **antes de salvar**:

A decisão é **100% pelo estado do pedido** (o campo `FRETEREDESPACHO` do ERP é só informativo):

- **Pedido sem nenhuma cotação no ciclo** — recebe a cotação padrão integral (aprovação automática 'C'), como sempre. Coleta 100% nesse caso segue direto, sem passo extra.
- **Pedido cotado (aguardando aprovação) ou já aprovado pelo gestor** — recebe a cotação padrão como **perna adicional**: a cotação da 101 é a perna 1, **continua na fila do gestor** e **nada é sobrescrito** (nenhuma cotação sai da fila por causa de uma coleta). Cada perna gera o próprio CTE, conferidos separadamente na 108. O resumo de confirmação lista esses pedidos e o valor rateado antes de salvar.
- **Perna adicional já aplicada** — bloqueia a recriação até a coleta padrão anterior ser **cancelada** (o cancelamento limpa a perna).

<Warning>
  Coleta **RECUSADA** (rotina 110) mantém a perna de redespacho gravada — a coleta ainda existe. Para recriar a coleta padrão dos mesmos pedidos, mude a coleta de RECUSADA para **CANCELADA** primeiro: o cancelamento reverte a perna e destrava a recriação.
</Warning>

## Campos do Formulário

| Campo | Obrigatório | Descrição |
|-------|:-----------:|-----------|
| Data de chegada | Sim | Data prevista de chegada do veículo |
| Transportadora | Sim | Transportadora responsável |
| N. Carregamento | Sim | Número do carregamento |
| Nome do motorista | Sim | Nome completo do motorista |
| CPF do motorista | Sim | Documento do motorista |
| CNH | Sim | Carteira de habilitação |
| Telefone | Não | Contato do motorista |
| Nome do ajudante | Não | Nome do ajudante |
| CPF do ajudante | Não | Documento do ajudante |
| Tipo de veículo | Sim | Categoria do veículo |
| Placa | Sim | Placa do veículo |
| Refrigerado | Não | Se o veículo é refrigerado |
| Observações | Não | Informações adicionais |



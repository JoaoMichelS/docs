---
title: "Pré-Cotação"
description: "Como criar e gerenciar pré-cotações no Alpex Digital Hub"
icon: "file-lines"
---

# Pré-Cotação

A pré-cotação é uma etapa preparatória que permite organizar os dados de frete e enviá-los para as transportadoras antes de formalizar a cotação. É útil para obter propostas de preço antecipadamente.

## Criar Pré-Cotação Manualmente

<Steps>
  <Step title="Acessar a tela de Pré-Cotação">
    No menu lateral, navegue até **100 - Gestão de Fretes > Gestão de Cotação > 106 - Pré Cotação**.
  </Step>
  <Step title="Clicar em Nova Pré-Cotação">
    Clique no botão **Nova Pré-Cotação** para abrir o formulário.
  </Step>
  <Step title="Selecionar a filial">
    Escolha a **filial** de origem no campo dropdown.
  </Step>
  <Step title="Selecionar o cliente">
    Busque e selecione o **cliente** destinatário.
  </Step>
  <Step title="Adicionar produtos">
    Adicione os **produtos** que serão transportados, informando quantidade e peso.
  </Step>
  <Step title="Verificar cálculo automático">
    O sistema calcula automaticamente o **peso total** com base nos produtos adicionados.
  </Step>
  <Step title="Salvar">
    Clique em **Salvar** para registrar a pré-cotação. Um email será enviado automaticamente para as transportadoras cadastradas.
  </Step>
</Steps>

## Importar um Pedido em PDF

<Steps>
  <Step title="Abrir a importação">
    Clique em **Importar Pedido**.
  </Step>
  <Step title="Escolher a filial e o arquivo">
    Selecione a **filial** e o **PDF** do pedido, com até 10 MB.
  </Step>
  <Step title="Enviar">
    Clique em **Importar Arquivo**. A tela mostra **"Lendo o PDF…"**. Você pode fechar a janela e continuar trabalhando: o resultado chega por aviso.
  </Step>
  <Step title="Conferir os itens">
    Se algum item não entrou, o aviso diz quantos ficaram de fora. Clique em **Ver** para saber o motivo de cada um.
  </Step>
</Steps>

- Cada pessoa tem uma leitura por vez.
- Se a leitura falhar, nada é criado. Você pode tentar de novo com o mesmo arquivo.
- O **mesmo PDF**, enviado de novo por você para a mesma filial em até **10 minutos**, não cria outra pré-cotação. O aviso leva à que já existe, pelo botão **Ver**.

<Note>
  A importação por planilha Excel saiu desta tela.
</Note>

## Tabela de Pré-Cotações

A tela lista todas as pré-cotações com as seguintes colunas:

| Coluna | Descrição |
|--------|-----------|
| **Cód. Pedido** | Código identificador da pré-cotação |
| **Código da Filial** | Código da filial de origem |
| **Filial** | Nome da filial |
| **Cód. Cliente** | Código do cliente |
| **Cliente** | Nome do cliente |
| **Peso Total** | Peso total calculado |
| **Custo Total** | Valor total da mercadoria |
| **Status** | Situação atual da pré-cotação |
| **Ações** | Botões de editar, visualizar e excluir |

## Filtros Disponíveis

- **Filial** — filtrar por filial de origem
- **Cliente** — filtrar por cliente
- **Produto** — filtrar por produto

## Editar, Cotar e Excluir

- Pré-cotação **aprovada** não pode mais ser alterada nem excluída.
- Se outra pessoa mudou a pré-cotação depois que você a abriu, o sistema avisa e não grava. Confira e repita a ação.
- A busca de cliente aceita nome, código ou CNPJ; a de produto, nome ou código.

## Funcionalidades Adicionais

- **Exportar para Excel** — exporte os dados filtrados em planilha
- **Personalizar colunas** — reordene e oculte colunas conforme sua necessidade
- **Notificação por email** — ao criar uma pré-cotação, o sistema envia automaticamente um email para as transportadoras com os dados necessários

<Note>
  A pré-cotação é uma etapa opcional. Você pode iniciar o processo diretamente pela cotação se já tiver os valores das transportadoras.
</Note>

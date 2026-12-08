---
title: "MSG0110 / MSG0161 — Execução pelo atalho incorreto"
weight: 20
---


Esses erros podem ocorrer quando o STCP é iniciado diretamente pelo executável `stcpclt.exe`.

![Mensagem MSG0110](erro-msg0110-01-mensagem.png)

![Mensagem MSG0161](erro-msg0161-02-mensagem.jpeg)

## Como corrigir

{{% steps %}}

### 1. Abra o configurador

Abra **Riversoft STCP OFTP Client Config**.

![Configurador](erro-msg0110-03-configurador.png)

### 2. Abra as propriedades do perfil

Selecione o perfil utilizado e clique em **Propriedades**.

### 3. Habilite o atalho na área de trabalho

Na guia **Geral**, marque **Adicionar atalho na área de desktop**.

![Adicionar atalho](erro-msg0110-04-marcar-atalho-desktop.png)

### 4. Salve

Clique em **OK** até fechar o configurador.

### 5. Execute pelo novo atalho

Use o atalho gerado na área de trabalho.

![Atalho correto](erro-msg0110-05-atalho-desktop.png)

{{% /steps %}}

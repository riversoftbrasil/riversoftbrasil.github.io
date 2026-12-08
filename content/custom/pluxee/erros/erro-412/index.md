---
title: "Erro 412 — Diretório RESTART ausente"
weight: 10
---


O erro **412** pode ocorrer quando a pasta `RESTART` foi removida da estrutura do perfil.

{{% steps %}}

### 1. Feche o STCP

Finalize o cliente antes de alterar as pastas.

### 2. Abra a pasta ENTRADA do perfil

Exemplo:

`C:\STCP-SODEXO\O0055SODEXO\ENTRADA`

### 3. Confira a pasta RESTART

Ela deve existir dentro de `ENTRADA`.

![Pasta RESTART](erro-412-01-pasta-restart.png)

### 4. Recrie se necessário

Se não existir, crie uma pasta com o nome exato `RESTART`.

### 5. Execute novamente

Abra o STCP e teste o recebimento.

{{% /steps %}}

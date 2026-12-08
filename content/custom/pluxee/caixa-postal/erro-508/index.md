---
title: "Erro 508 — Caixa postal bloqueada"
weight: 40
---

O erro **508** indica que a caixa postal está bloqueada no servidor da Pluxee.

{{% steps %}}

### 1. Altere a senha provisória

Acesse `https://intranet.pluxee.com.br/stcp/` e conclua o desbloqueio.

### 2. Abra o configurador

Abra o **Riversoft STCP OFTP Client Config** e acesse o perfil utilizado.

### 3. Atualize a senha

Informe a nova senha nos campos **Senha** e **Confirmar**.

### 4. Salve e teste

Clique em **OK** e execute o atalho do perfil.

{{% /steps %}}

![Exemplo do erro 508](erro-508-01-mensagem.png)

{{< details title="A caixa continua bloqueada" closed="true" >}}
O bloqueio precisa ser validado pela Pluxee no servidor da caixa postal.
{{< /details >}}

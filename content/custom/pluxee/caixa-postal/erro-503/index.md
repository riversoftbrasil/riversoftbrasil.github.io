---
title: "Erro 503 — OID incorreto, não cadastrado ou caixa postal não criada"
weight: 20
---

O erro **503** indica que o código da caixa postal (**OID / Odette ID**) utilizado na conexão não foi reconhecido pelo servidor.

Isso pode acontecer porque:

- o OID foi digitado incorretamente no STCP;
- a caixa postal ainda não foi criada no ambiente da Pluxee;
- foi informado o OID de outra operação/produto;
- existe uma inconsistência no cadastro da caixa postal no servidor.

## Primeiro: confira a configuração local

{{% steps %}}

### 1. Abra o configurador

Abra o **Riversoft STCP OFTP Client Config**.

### 2. Abra as propriedades do perfil

Acesse **Perfis**, selecione o perfil utilizado e clique em **Propriedades**.

### 3. Confira o OID

No campo **OID (Odette ID)**, confirme se o código corresponde exatamente ao fornecido pela Pluxee.

### 4. Salve e teste

Clique em **OK**, feche o configurador e execute o atalho do perfil.

{{% /steps %}}

![Exemplo do erro 503](erro-503-01-mensagem.png)

## Se o OID está correto e o erro continua

Não reinstale o STCP como primeira tentativa.

Peça à Pluxee para confirmar:

1. se a caixa postal foi realmente criada;
2. se o OID informado está ativo no servidor;
3. se a caixa pertence ao produto/operação que está sendo utilizada;
4. se existe uma caixa postal diferente para aquele produto;
5. se o estabelecimento foi associado à caixa correta.

{{< callout type="warning" >}}
Em cenários em que a caixa postal ainda não existe no servidor, corrigir ou reinstalar o STCP no computador não elimina o erro 503. O cadastro precisa ser regularizado pela Pluxee.
{{< /callout >}}

{{< details title="Não possuo o OID ou não sei qual utilizar" closed="true" >}}
Solicite à Pluxee o código da caixa postal correspondente ao estabelecimento e ao produto que será utilizado.
{{< /details >}}

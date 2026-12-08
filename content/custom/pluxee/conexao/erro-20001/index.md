---
title: "Erro 20001 — Certificado ou endereço de conexão"
weight: 20
---


O erro **20001** pode estar relacionado ao certificado SSL ou a uma configuração antiga de endereço.

![Exemplo do erro 20001](erro-20001-01-mensagem.png)

## Primeiro: confirme o endereço

Antes de trocar o certificado, confirme que o perfil utiliza `stcp.pluxee.com.br` na porta `443`.

## Atualização automática

Para versões **5.0.0.1 ou superiores**:

{{% steps %}}

### 1. Abra o configurador

Abra o **Riversoft STCP OFTP Client Config**.

### 2. Acesse Avançadas

Localize **Controle de Atualização**.

### 3. Selecione Automático

Marque **Automático** e clique em **OK**.

![Controle de atualização automático](alteracao-endereco-05-controle-atualizacao.png)

### 4. Execute novamente o STCP

Valide a conexão.

{{% /steps %}}

{{< details title="Atualização manual do certificado" closed="true" >}}

Use este procedimento quando o controle automático não for utilizado.

1. Baixe `https://www.riversoft.com.br/produtos/pluxee/stcp-pluxee-cert.zip`.
2. Extraia o arquivo.
3. Abra a pasta `Certs` no diretório de instalação do STCP.
4. Copie os arquivos extraídos.
5. Se o Windows perguntar, selecione **Substituir o arquivo no destino**.

![Substituir arquivo de certificado](alteracao-endereco-06-substituir-arquivos.png)

6. Execute novamente o STCP e teste a comunicação.

{{< /details >}}

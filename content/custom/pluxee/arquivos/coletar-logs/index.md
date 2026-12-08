---
title: "Coletar logs para análise"
weight: 30
---


Use este procedimento quando houver um erro no STCP ou quando o suporte solicitar evidências da comunicação.

## Arquivos necessários

**Log do sistema**

`C:\STCP-PLUXEE\Log\AAAAMMDD.msg.txt`

**Log de comunicação**

`C:\STCP-PLUXEE\O0055PLUXEE\Log\AAAAMMDD.O0055PLUXEE.msg.txt`

{{% steps %}}

### 1. Identifique a data e o horário

Anote quando o problema ocorreu.

### 2. Localize o log do sistema

Abra `C:\STCP-PLUXEE\Log` e selecione o arquivo da data correspondente.

### 3. Localize o log de comunicação

Abra `C:\STCP-PLUXEE\O0055PLUXEE\Log` e selecione o arquivo da mesma data.

### 4. Envie os dois arquivos

Inclua também OID, data/hora, código do erro, versão do STCP e sistema operacional.

{{% /steps %}}

{{< details title="Instalação em outro diretório" closed="true" >}}
Se o STCP foi instalado fora de `C:\STCP-PLUXEE`, procure as mesmas subpastas dentro do diretório utilizado na instalação.
{{< /details >}}
